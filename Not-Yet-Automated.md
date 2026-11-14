# Not Yet Automated

This page lists the gaps. A trigger listed here is recognised with nothing yet able to act on it, or understood only as a one-off.

## The Track by Hand message

When a combat starts, each player gets a whispered chat message listing the triggers and features of their heroes that Triggers doesn't remind them about, so nobody assumes it is all automated. The Director gets the same for every other combatant. A player with several combatants gets them all in one message, folded by combatant.

It lists lines that are not automated yet, lines Triggers can't read, lines set aside for later, passive features, lines that are only partly automated, and abilities whose effect is played by hand. Where one of these reasons fits, a row says so: **Uses an Area**, **Needs a Choice Made in Play** or **Summons and Companions**. Turn it off with **Track by Hand Message** in the settings.

## Recognised, not automated

The parser reads these two events correctly and scopes them properly. Nothing watches for them yet, so an ability using one shows **Not automated yet** on its badge with the clause named.

| Event | Fires when | Why it is waiting |
|---|---|---|
| `ZONE_ENTER` | A creature enters an area | Needs the region and area work |
| `ZONE_TURN_START` | A creature starts its turn in an area | Needs the same |

`USES_ABILITY`, `MOVES`, `SAVING_THROW` and `RESISTS_POTENCY` used to sit in this table. All four are watched now: see [Supported Triggers](Supported-Triggers).

## Lines set aside for later

Trigger lines in features and in other abilities' text can be marked **Later** when they need something the module cannot track yet, such as opportunity attacks, summons, companions or a placed area. A Later line gets no coin and is never offered, so play it by hand for now. The Track by Hand message lists it at the start of each combat. See [Feature Triggers](Feature-Triggers#the-later-lines) and [Ability Triggers](Ability-Triggers#areas-and-zones).

## One-off events

Some abilities are too specific to parse generally, so they are described by hand in the module's special-case list. They work, but only for that ability, and the event exists nowhere else:

`NARRATIVE`, `MECHANISM`

`TEST_FAILED`, `MARKED` and `RESOURCE_GAIN` are read from trigger text now and offered in the trigger builder, but nothing watches for them in general yet, so a trigger read with one shows **Not automated yet**.

`GRAB_ENDS` and `STAMINA_BELOW` are read from trigger text and detected: a grab ending, and Stamina dropping below a fixed number.

`POWER_ROLL_RESULT` has also left this page. A trigger that names an outcome, such as "obtains a tier 1 outcome", is now watched on both sides of the roll and reaches the stack: see [Supported Triggers](Supported-Triggers).

Twenty-five abilities are handled this way, including the seven turn takers (Hesitation Is Weakness, Prescient Grace, Fulfill Your Destiny, Time Loop, Arrestor Cycle, Do Not Hesitate in the Wode, Wode Sickness), Blood for Blood and the trap mechanisms.

## Flags you may see on a badge

**Needs Draw Steel: Combat Tools data to detect.** The trigger depends on state only that module tracks, such as being Marked. Without it the trigger cannot be seen at all.

**Revisit.** The trigger is described but the description is known to be incomplete or uncertain, so it is flagged rather than trusted. These are abilities worth checking by hand at the table.

**Bespoke effect.** The ability's effect is peculiar enough that automating it would get it wrong. The two Devilish abilities, Charm and Suggestion, make the striker roll a Presence test after the devil answers, and their effect depends on that test's tier: Charm picks a new target, halves the damage or adds a bane, and Suggestion charms, picks a new target or adds a bane. The module leaves the effect alone and only tells you the trigger fired.

## Known gaps in what is automated

**Form Changes needs a list.** Triggers does not know on its own which abilities change a creature's form. Another module supplies that list, and with none, `FORM_CHANGES` never fires.

**Size Changes reads effects only.** `SIZE_CHANGES` fires when an effect that changes size is applied. A size typed straight onto the sheet does not count.

**Whole-ability changes need a power roll.** A trigger that changes every target of the triggering ability only holds the ability after its power roll, against an ability with targets. Otherwise it is offered on the stack as an ordinary trigger, and a halving is made by hand.

**Extra damage of another type needs Combat Tools.** A trigger that adds damage of a type the ability does not deal needs Draw Steel: Combat Tools 1.2.7 or newer. On Draw Steel 1.2, with Combat Tools' **Extra Damage of Another Type** on **Its Own Hit**, the bonus is not added to the chat message yet: a notification names the target and the damage, to apply by hand.

**Draw Steel 1.2 needs Combat Tools for chat message changes.** On 1.2, roll changes, potency changes, damage bonuses, halving the strike, re-tiering, take back and squad damage reach the chat message through Combat Tools. Without it, they are made by hand.

**Two Directors need a Primary.** One Director must hold the Primary Director seat, in Draw Steel: CTLib's settings. This is set automatically for the first to load, so it only matters if you reassign it.

## Manual override

Any trigger the parser gets wrong or cannot read can be described by hand in [the trigger builder](The-Trigger-Builder): click the coin on the trigger text and give it the event and scope yourself. A manual description **always wins** over the parser, so it will not be undone by a later update, and the badge reports it as a manual override so you can tell at a glance which abilities carry one.

This is the intended answer for anything on this page. If an ability matters to your table and the module cannot read it, describe it yourself rather than waiting.

## Related Pages

- [Supported Triggers](Supported-Triggers)
- [Automation Tiers](Automation-Tiers)
