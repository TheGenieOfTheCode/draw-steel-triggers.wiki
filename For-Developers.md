# For Developers

Everything here is reached through the module's API:

```js
const dst = game.modules.get("draw-steel-triggers")?.api;
```

It is available from `ready` onwards. Guard for the module being absent or disabled.

## Adding a trigger the parser cannot read

The main extension point. Some abilities are worded too specifically to parse in general, so they are described directly instead.

```js
dst.registerSpecialCase("my-homebrew-ability", {
  clauses: [{ event: "TURN_START", scope: "ENEMY", qualifiers: ["within 5 squares"] }],
});
```

The id is the ability's dsid. `dst.generateDSID(name)` produces one from an ability's name using the same rules the module uses internally, so `"Is This What They Taught You?"` becomes `is-this-what-they-taught-you`.

A clause takes an **event** and a **scope**, both listed on [Supported Triggers](Supported-Triggers), plus optional **qualifiers**. It throws if given no clauses, rather than registering something that can never match.

Registering clears the parse cache, so a registration made after load takes effect immediately.

An optional `flag` marks a case as needing attention: `"REVISIT"` if the description is known to be incomplete, `"DSCT_ONLY"` if it depends on state only Combat Tools tracks. Both show on the ability's badge.

## Reading what the module knows

| Call | Returns |
|---|---|
| `getParsedTrigger(item)` | The parsed trigger for an ability, cached |
| `parseTrigger(text, options)` | Parses trigger text directly, without an item |
| `getTriggeredAbilities(actor)` | Every triggered ability on an actor |
| `isTriggeredAbility(item)` | Whether an item is a triggered or free triggered ability |
| `isMaliceAbility(item)` | Whether it is a malice ability |
| `isImplicitMaliceTrigger(item)` | Whether its trigger is implied by being malice |
| `computeAutomationLevel(item)` | The badge level and its detail lines |
| `scanWorld()` | A summary of every triggered ability in the world, for diagnostics |
| `clearParseCache()` | Drops the cache, for when you have changed something underneath it |

`parseTrigger` is the one to reach for when you want the parse without a Foundry item, such as in a test.

## Derived trigger abilities

With **Derived Trigger Abilities** on, every trigger line Triggers finds in a feature, or in another ability's text, becomes an ability of its own on the actor, linked to its source. Triggers builds them, keeps them in step with the source text, and leaves them alone once a user edits one. Two extension points shape what gets built.

### Naming them

By default a line takes its item's name, numbered when there are several: *Judgement 1* to *Judgement 6*. Give lines better names with `registerDerivedNames`:

```js
const undo = dst.registerDerivedNames({
  "judgement#1": "Holy Retribution",
  "growing-ferocity-you-push-a-creature-on-a-turn-t4": "Berserker's Momentum",
});
```

A key is either a **line key** or `<source dsid>#<n>`, where `n` counts the item's lines from 1 in the order they appear, the same number the default name uses. `dst.derivedLines(item)` lists an item's lines with their key, current name, trigger and effect, which is the easy way to find a key.

Pass a function instead of a map when names depend on something else. It receives `{ item, line, key, index, sourceDsid }` and returns a name, or nothing to let the next source answer.

Which name wins, highest first:

1. A rename on the derived ability itself. It is kept through every sync.
2. A name saved for the line in the trigger builder.
3. The most recent `registerDerivedNames`, then earlier ones. Triggers registers its own defaults first, so any module that registers overrides them.
4. The numbered default.

`registerDerivedNames` returns a function that removes the registration. Registering or removing after load renames existing derived abilities straight away.

### Changing what they become

Every time Triggers builds or syncs a derived ability it calls a hook with the data it is about to write:

```js
Hooks.on("draw-steel-triggers.derivedSpec", (spec, { source, line }) => {
  if (source.system._dsid !== "judgement") return;
  spec.flags["my-module"] = { glows: true };
});
```

`spec` is ordinary item data (`name`, `img`, `system`, `flags`): change it in place. `source` is the item the line came from and `line` the parsed line, with `key`, `trigger`, `effect` and `parse`.

- **It runs on every sync, so be deterministic.** The same source and line must always give the same result, or the ability is rewritten on every load.
- **What you add becomes part of the ability.** It is included in the stamp Triggers uses to decide whether a sync is needed, so it survives syncs and never counts as a user edit.
- **Flags clean up after you.** Flags you added under your module's scope are removed once you stop adding them. Flags you never added through the hook, such as a lock a user set, are left alone.
- **Edited abilities are not synced.** Once a user edits a derived ability it keeps what it has until they choose Resync.
- **Tell Triggers when your answer changes.** If your handler depends on data you load later, call `dst.refreshDerived()` once it is ready, and every actor's derived abilities are rebuilt.

### Enhanced versions with Combat Tools

Combat Tools uses that hook to offer Enhanced versions of derived triggers. An entry in its **Enhanced Abilities** or **Enhanced Features** compendium names the lines it enhances in `flags.draw-steel-combat-tools.derivedLine`, a line key or a list of them. Each matching derived ability then gains the entry's Combat Tools effects, its power roll if it has one, and its flags, and shows the Enhanced badge. It follows Combat Tools' **Keep Enhanced Abilities Current** setting. Combat Tools' usual swap leaves derived abilities alone, because Triggers owns them.

## Firing an event yourself

```js
dst.dispatchTriggerEvent({
  event: "TAKES_DAMAGE",
  subjectActor: actor,
  subjectToken: token,
  causeLabel: "a falling rock",
});
```

This is how a module with its own mechanics gets triggers to notice them. It collects matches, and depending on the event and the settings either prompts on the stack or posts reminders.

**It returns immediately unless the caller is the Primary Director**, the Director that Draw Steel: CTLib names for every Draw Steel module. That is deliberate: one client arbitrates, so dispatching from every client would produce duplicates. Call it on whichever client the event happened on and let the module decide.

## Supplying a roll change when a trigger is used

Some triggered abilities change the roll in a way only their own module knows, decided at the moment they are used. Register a provider for the ability's dsid and Triggers asks it when the trigger is used:

```js
dst.registerRollModProvider("my-homebrew-ability", async ({ item, actor, messageId, subjectTokenUuid }) => {
  return { autoTier: 3 };
});
```

An ability with a provider holds the result of the triggering roll, like any roll modifying trigger, and its stack entry shows a **Changes the roll** chip. When the hold resolves, Triggers calls the provider on the Primary Director's client with the used item, its owner, the triggering message's id and the token the trigger answered, if it answered one. Return `null` to change nothing.

| Field | Does |
|---|---|
| `diceTotal`, `dice` | A new base roll: the natural total, and optionally the dice that make it up |
| `autoTier` | An automatic tier outcome, 1 to 3 |
| `edges`, `banes`, `negateBane` | Edges or banes to add, or one bane to remove |
| `bonus` | A flat bonus to the total |
| `tierShift` | Moves the tier up or down |

With Combat Tools 1.2.5 or newer, `diceTotal` and `autoTier` are added to the card as Combat Tools modifiers, so every other modifier and anything else that changes the tier still applies. A new base roll replaces the dice; an automatic tier outcome leaves them alone. When either is returned, the other fields are ignored. Without Combat Tools, and for the other fields, Triggers overrides the target's result directly.

| Call | Does |
|---|---|
| `registerRollModProvider(dsid, provider)` | Adds the provider for that dsid, or replaces it |
| `unregisterRollModProvider(dsid)` | Removes it |
| `estimateRollModTier({ messageId, targetKey, rollMod })` | The tier a roll change would give on that message, for showing an estimate before it is used. `targetKey` is the target's token uuid with each `.` written as `__`, and defaults to the first target |

## Triggered action state

| Call | Does |
|---|---|
| `isTriggeredActionSpent(combatant)` | Whether their triggered action is used this round |
| `setTriggeredActionSpent(combatant, spent)` | Sets it |

The module resets these itself each round. Set them only if your own mechanic spends or refunds a triggered action.

## The stack

`getQueueMirror()` returns the current stack entries as plain data, the same list the stack window renders. It is a mirror, so treat it as read only.

`StackWindow.open()` opens the window, which is what the scene control button does.

## Snooze

`isActorSnoozed(actor)` and `toggleSnooze()`. A snoozed owner stops being offered triggers until they unsnooze.

## Ignoring items

A module that adds items Triggers should leave alone can register an ignore rule. An ignored item is never read for triggered abilities, feature and ability trigger lines, heroic resource gains or the Malice menu.

```js
dst.registerIgnoreRule("my-module", (item) => item.getFlag("my-module", "noTriggers") === true);
```

| Call | Does |
|---|---|
| `registerIgnoreRule(id, rule)` | Adds the rule called `id`, or replaces it. `rule(item)` returns `true` to ignore the item |
| `unregisterIgnoreRule(id)` | Removes it |
| `isIgnored(item)` | Whether any rule ignores the item |
| `refreshIgnored()` | Tells open sheets and the trigger list to read again, for when your rule's answer changes |

Registering or removing a rule refreshes on its own. A rule that throws is logged and counts as `false`.

## Missing something?

If Triggers doesn't offer something you need, say so in [Issues](https://github.com/TheGenieOfTheCode/draw-steel-triggers/issues). I'd rather hear what you need than build stuff nobody will use.

## Related Pages

- [How Triggers Work](How-Triggers-Work)
- [Supported Triggers](Supported-Triggers)
- [Not Yet Automated](Not-Yet-Automated)
- [Automated Messages](Automated-Messages)
