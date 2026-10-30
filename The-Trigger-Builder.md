# The Trigger Builder

The Trigger Builder shows you how Triggers read a trigger, and lets you correct it. Use it when the parser got something wrong, when it could not read the trigger at all, or when your table runs an ability differently from the book.

## Opening it

- **Triggered abilities.** On the ability's sheet, click the coin at the start of the trigger text. While you edit the sheet, the wrench button beside the Trigger field opens it too. This works for triggered abilities, Malice abilities and [derived trigger abilities](Feature-Triggers#derived-trigger-abilities).
- **Feature lines.** A trigger line inside a feature's description carries its own coin. Click it to open the builder for that one line.
- **Heroic resource gains.** A line that grants a heroic resource carries a resource token. Click it to open the builder for that gain.

You need to own the item. Coins on monster features only appear for the Director.

## The header

The top of the window shows the ability, its owner and the trigger sentence. The sentence is split into coloured pills, one colour per clause: who the trigger watches, what happens, and any condition attached. Hover a pill to see which clause it belongs to, and click it to jump straight to that setting on the Trigger tab.

The window has three tabs: **Trigger**, **Impact** and **Configuration**.

## Trigger tab

Each clause gets a row showing its Event, Scope and Range. A trigger that says "or" usually has two clauses. Click a row to expand it, use **+** to add a clause, or use the row's menu to duplicate or remove one.

- **Event** is what happens, such as Takes Damage or Force Moved. The list is grouped into Common, Rare and Bespoke, and a short description sits under it saying what the event does and whether Triggers watches for it. Every event the parser can read is in the list, including Gains Temp Stamina, Gains Surge, Teleports, Size Changes, Form Changes, Malice Spent, Stamina Below and Grab Ends. Bespoke keeps only Mechanism, Narrative and Unknown.
- **Scope** is who it must happen to, seen from the owner's side: Self, Target, Ally, Enemy, Any, Self Or Ally and a few rarer choices.
- **Range** is how close the triggering creature must be to the owner:
  - **Ability distance** uses the range printed on the ability, such as Melee 1.
  - **Anywhere** has no limit.
  - **Within squares...** takes a number.
  - **A characteristic score** uses one of the owner's characteristics.
  - **One of this creature's abilities** measures by the distance of an ability the owner has, or a melee or ranged free strike.

Some events add settings, such as **Measured to the attacker** for damage events. Targeted By Strike and Targeted By Ability get a **Timing** choice: before the roll, which pauses it so the trigger can change the roll or retarget the strike, or after the roll, which holds the damage and effects while the owner decides.

### Qualifiers

Qualifiers are the conditions on an event, such as a damage type or a condition the creature must have. Each one is a pill, coloured by where it came from:

- **Parser**: read from the trigger text.
- **Effect**: read from the effect text.
- **Bespoke**: set by one of Triggers' hand-written special cases.
- **Manual**: your own change.
- **Not checked**: shown, but not enforced.

Triggers reads Not checked words but cannot test them yet, so the trigger can come up when they are not true. That part is your call at the table.

Click a pill to view or change it, or **+** to add one. That opens the Qualifier window, where qualifiers are grouped by subject, such as The roll, Damage or Movement. Each has a description, examples and rules you switch on; anything left off is not checked. A qualifier that does nothing for this clause's event is marked "not for this event" and cannot be applied. Choose **Apply**, **Remove** or **Cancel**.

## Impact tab

An impact is what using the trigger actually does to the game. The tab shows the ability's effect text first, with pills on the words each impact was read from. Click a pill to jump to its impact. To tie an impact to different words, select them and pick the impact from the menu.

Below is the list of impacts, each tied to a clause. **+** only offers what the clauses' events can support. Expand an impact to tune it or move it to another clause, and use its menu to unlink its words or remove it.

The impacts include:

- **Hold the Damage**, so it waits before landing while the owner decides. Halving, reducing or redirecting the held damage all need it.
- **Halve the Strike's Damage**, **Redirect the Strike** and **Change the Roll** (edges, banes, a bonus or a tier shift).
- **Change the Forced Movement**: further, less, either one picked on use, taken over by the owner, a push turned into a slide or pull, and more. With **Move further or less (picked on use)**, the owner chooses increase or reduce each time they use the trigger.
- **Shorten the Fall**, **Raise or Lower the Fall**, **Land Safely** and **Stop the Fall**. **Raise or Lower the Fall** asks the owner which way when they use the trigger.
- **Change the Potency** of the triggering chat message's effects for the target, on one effect picked when it lands or on every potency effect, optionally only when the trigger's heroic resource spend is paid. Pick a **Characteristic** to change it by the owner's score times the amount, or leave it on a flat number. Draw Steel: Combat Tools 1.2.5 or newer shows it on the chat message and checks it.
- **Damage Bonus**, **Change the Damage Type**, **Mark the Victim**, **Mark Whoever Dealt It** and **Take the Turn**.

A trigger that changes the whole triggering ability (see [Trigger Effects](Trigger-Effects#changing-the-whole-ability)) is read from its effect text and has no impact in this list.

Rows marked for the whole trigger, such as **Resource Cost** or **Use Up a Consumable**, are read from the item and changed elsewhere. A heroic resource gain sets its amount here, under **Gain Heroic Resource**.

If an impact no longer fits its clause's event, it is flagged, and saving drops it.

## Configuration tab

For an ability, set **How Often** it can be used (no limit, or once per round) and whether it counts as a **Malice Action**: automatic, always or never.

For a feature line, you can rename it, turn it on or off, and choose what it **Uses**: a triggered action, a free triggered action or no action. **Never Use Automatically** keeps it waiting on the stack for a decision. **Limit** caps it per round, turn or encounter. **Prerequisites** set a minimum level and a minimum heroic resource held this turn. **Countdown** makes a used line wait until a count reaches 0.

For a heroic resource gain, you can rename it, choose whether to gain it automatically, and set how often. A line that adds to other gains, such as the Troubadour's Melodrama, opens on this tab alone; pick the gain it adds to under **Adds to**.

## Saving

**Save Override** stores your version on the ability. From then on your version wins over the parser, so a later update will not undo it, and the badge reads **Manual trigger override**. Closing the window without saving discards your changes.

**Reset to Parser** deletes your override and hands the trigger back to the parser. It only becomes available once an override exists.

On a feature line, the Director also sees **Ignore this feature**. It removes every trigger line from that feature, for every hero, and adds it to the Ignored Features setting. Remove it from that setting to bring it back.

## Related Pages

- [How Triggers Work](How-Triggers-Work)
- [Feature Triggers](Feature-Triggers)
- [Ability Triggers](Ability-Triggers)
- [Supported Triggers](Supported-Triggers)
