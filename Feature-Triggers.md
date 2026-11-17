# Feature Triggers

Plenty of triggers are not triggered actions at all. They sit inside a hero's features, ancestry traits, titles, perks, complications, kits and treasures. The module reads those lines too, and offers them on the [Trigger Stack](The-Trigger-Stack) like any triggered ability. Turn off **Feature Triggers** in the module settings and none of them are offered.

## What counts as a trigger line

The module reads the description of each feature, one sentence at a time. A sentence becomes a trigger line when:

- it names a moment, starting with words like *when*, *whenever*, *each time* or *the first time*, or it says it uses a triggered action or a free triggered action
- what follows actually does something in play: damage, a condition, a shift, a roll, a resource

Passive sentences ("While you are...", "As long as...") are not triggers, and neither is backstory. A list that starts "use one of the following triggered actions" becomes one line per option, and only one of them can be taken.

Some lines read like triggers but are not, and a hand-checked list skips them. Lines about respites, downtime, montages, negotiations, projects or travel count as out of combat and are left alone too. Monster and retainer features are read the same way.

Damage a line deals never sets off that same line, so a line that hurts several creatures, such as Bloodbound Band's Blood Debt, cannot set itself off again.

## The "Later" lines

Some lines are real triggers the module cannot watch yet, such as opportunity attacks, teleports, the Summoner's Range and a companion growing in size. Each is set aside on purpose with a note of what it waits on. A Later line gets no coin and is never offered, so play it by hand for now.

## Companions and summons

Triggers knows a hero's companion and which creatures an ability summoned, so lines about them fire:

- **Your companion:** Ferocity and Unleash the Beast gain ferocity when a creature adjacent to your companion takes damage, Ride Along makes you take the same damage as your companion while you ride along, and There For Each Other comes up when you or your companion use The Pack Defends.
- **Rampage:** whenever you or your companion spend ferocity, your companion gains that much rampage, and loses it at the end of the encounter. At 8 rampage your companion is rampaging: Feral Strike comes up on the Trigger Stack at the end of each of your turns, and you gain 2 surges for each ally it damages, 3 from 16 rampage at level 4. At 12, your companion gains the Rampage feature's damage immunity. At 16 (level 4), Feral Strike deals extra damage equal to their Intuition. Slake My Thirst in Blood gives 2 surges while your companion is rampaging. Growing in size at 20 and 24 rampage is played by hand.
- **Summons:** a creature counts as summoned when an ability's summon placed it. With the enhanced versions from Draw Steel: Combat Tools, Cavalry Call comes up when one of its minions damages an enemy, and Summon Source of Earth when the Source is reduced to 0 Stamina.

## The coin

Every trigger line gets a small coin in front of it, on the item sheet and the actor sheet. Hover it to see the line's name, its action, and how much is automated. On monsters and retainers, only the Director sees coins.

Click the coin to open that line. If it has a derived ability (see below), its ability sheet opens. Otherwise the coin opens the line in [the trigger builder](The-Trigger-Builder), where you can:

- rename the line or turn it off
- set what it **Uses** and its **Limit**
- tick **Never Use Automatically**
- set **Prerequisites** and a **Countdown**
- describe the trigger by hand when the parser read it wrong

If the feature already exists on the actor as its own triggered ability, its line starts off, so the trigger is never offered twice.

## Derived trigger abilities

With **Derived Trigger Abilities** on (the default), each trigger line becomes its own triggered ability on the actor, listed with the others and tagged *From* its source feature. These abilities follow their source: change the feature's text, level up into a new line, or remove the feature, and they update to match.

A derived ability's flavor text is the italic flavor line at the top of its source item, when the item has one. Its last line, **Derived**, links the feature or ability it comes from, so nobody mistakes it for an ability from the book.

**Edit one to correct it.** Change its trigger, effect or type and the ability is marked **Edited** and stops following its source. Its new trigger text is what the module watches from then on. A **Resync** link on the ability puts the source text back. Renaming it or changing its image does not count as an edit.

**Delete one to ignore it.** The line is added to Ignored Features for everyone, and every Director gets a whispered message saying who deleted it. Remove it from that list to bring it back.

Turn the setting off and the derived abilities are hidden, and the lines go back to working straight from the feature.

**Link Derived Triggers in Chat** sits under it, on by default. When an ability's chat message contains a trigger that became its own ability, the message shows a link to it instead of the full text. Abilities only, not features.

## Mandatory, optional and costless lines

A line is **mandatory** when it uses no action and always happens: "you gain a surge", not "you can shift 1 square". A line is **costless** when it does not spend a heroic resource.

Two settings decide what happens without asking:

- **Automatically Use Mandatory Costless Triggers** (on by default). Lines that always happen and cost nothing, such as damage bonuses and changes to forced movement or falls, apply on their own. When off, they wait on the stack like any other.
- **Automatically Use All Costless Triggers** (off by default, and needs the setting above). Optional lines that cost nothing are also used the moment they reach the stack. Triggered actions and once per round lines still wait.

**Never Use Automatically** in the trigger builder keeps a single line waiting on the stack whatever these settings say.

## Once per turn, round or encounter

When a line says "once per round", "the first time each turn" or similar, its limit is set to match. Once used from the stack, it is not offered again until the next turn, round or encounter. You can change the limit in the trigger builder.

## Consumables

A trigger on a consumable treasure stops being offered once the hero has none left.

When a hero uses a consumable's derived trigger ability, a message is whispered to them and the Director with a **Use One** button. With **Spend Consumables Automatically** on, one is taken straight away instead.

## Feature Messages on Share

With **Feature Messages on Share** on, Share on a feature, perk, ancestry trait or complication posts a message shaped like an ability. Its gains, damage, conditions and rolls become buttons on the message.

Right click a feature with trigger lines to pick its message style. **Chat Message: Trigger** posts each trigger line as its own ability message, with its trigger, effect and limit. If there are several lines, Share asks which one. **Chat Message: Full Description** switches back to the whole text.

## Ignored Features

**Ignored Features** in the module settings lists every feature that never gets feature triggers. Click one to stop ignoring it, or start typing a name to add one.

The Director can also click **Ignore this feature** in a line's trigger builder. That removes every trigger line from the feature, for every hero, and adds it to the list.

## Basic Malice features

With **Add Basic Malice Features** on, every hostile monster that joins a combat gets **Brutal Effectiveness** and **Malicious Strike** on its sheet, the two Malice features every monster can use. A monster that already has them is left as it is, and creatures owned by a player are skipped.

## Related Pages

- [How Triggers Work](How-Triggers-Work)
- [The Trigger Stack](The-Trigger-Stack)
- [The Trigger Builder](The-Trigger-Builder)
- [Ability Triggers](Ability-Triggers)
- [Settings Reference](Settings-Reference)
