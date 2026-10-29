# Heroic Resource Gains

Most classes gain their heroic resource from something that happens at the table: a Fury taking damage, a Censor's judged foe striking them, a Troubadour watching a hero fall. Triggers reads those lines straight out of each hero's features and hands out the resource when the event happens, so nobody has to remember to click.

## What gets read

Triggers looks through every feature and subclass on a hero for sentences that gain that hero's heroic resource. Each one becomes a gain with a name, such as Ferocity from Taking Damage or Drama from a Natural 19 or 20.

Gains only run during a started encounter, and only for heroes in the combat tracker. A defeated hero gains nothing, with one exception: Drama keeps coming, because a Troubadour can still earn it after death.

The events Triggers can watch include taking or dealing damage, becoming winded, dying or dead, forced movement, using an ability, regaining Stamina, gaining a condition, gaining temporary Stamina, gaining a surge, teleporting, changing size or form, the Director spending Malice, and rolling a natural 19 or 20 on a power roll. Some gains also check an extra detail before they fire:

- the attacker or the damaged creature is judged or marked by you
- the damage is not untyped or holy, or is one of the damage types the line names
- the damage used 1 or more surges, or 3 surges
- the ability costs Malice
- the creature is within your line of effect
- three or more heroes used an ability this turn
- a hero died
- a creature took more damage in a single turn than 5 + your level
- the triggered action used imposes a bane, or halves or reduces damage

A gain line can watch several events at once, such as "you or a creature within 10 squares takes fire damage, or is made frightened". Any one of them grants the gain.

Distances in the text count too. A Conduit's "a creature within 10 squares" only fires when that creature is within 10 squares of the Conduit.

## How often a gain fires

The wording decides the limit. "Each combat round" or "each round" means once per combat round. "The first time" with no round mentioned means once per encounter. Anything else fires every time the event happens.

If one feature raises another, as in "gain 2 instead of 1", the higher amount is used and the gain message says which feature raised it. Amounts written as dice, such as 1d3, are rolled.

## Markers in the feature text

Each gain line in a feature's description gets a small heroic resource token in front of it. Hover it to see what Triggers makes of the line:

- **Automatic.** Triggers gains it for you.
- **Not detected yet.** Triggers reads the line but cannot watch for that event, and the tooltip says why.
- **One of the events you can choose.** Features that say "choose one of the following" start with every choice off.
- **Turned off.**

Clicking the token opens the trigger builder, where anyone who owns the hero can turn the gain on or off, change its name and amount, set how often it fires, and rewrite the event if Triggers misread it.

## The two modes

The **Heroic Resource Gains** setting has three choices.

**Gain Automatically** is the default. The resource goes up the moment the event happens and a message posts in chat.

**Offer on the Trigger Stack** puts each gain on the stack as a pending entry instead, reading something like "Gain 1 ferocity: you take damage". **Use** grants it and posts the same message. **Decline** passes, and a once per round or once per encounter gain counts as spent, so it is not offered again until the limit resets.

**Off** turns gains off entirely.

## The gain message

Every gain posts a message in the system's own style. It names the hero, the amount and the resource, shows the value before and after, and quotes the rule that granted it. A rolled amount shows its roll.

The message has an **Undo** button for the Director and the hero's owners. Undo takes the resource back, removes the message, and frees up a once per round or once per encounter gain so it can fire again. The button disappears once the encounter that granted the gain is over.

## In the trigger list

With **Resource Gains in the Trigger List** on, the Trigger Stack's trigger list gets a Heroic Resource Gains section. Each hero's working gains are listed with the amount they grant, and you can snooze any of them like any other trigger. A snoozed gain stops firing until the snooze runs out.

Players see the section for their assigned character, open. The Director sees every hero's gains, folded away under the rest of the list. This is a per-player choice, and the section never appears while gains are turned off.

## Resources UI Sync

This setting is on by default. It carries a Resources UI badge and is greyed out while Draw Steel - Resources UI is not active. It works while Resources UI's Combat Tracking is on; with Combat Tracking off, Triggers keeps its own count of what has been gained.

When Triggers grants a gain, it finds the matching entry in Resources UI and marks it used, so the player does not claim it a second time there. It works the other way too: if the player already marked that entry used in Resources UI, Triggers does not grant a limited gain again.

Pressing the undo button in Resources UI also takes back the gain Triggers made, message and all.

With Resources UI's Shared Combat Tracking on, Resources UI only resets its used marks each turn and round for heroes a player is assigned. Triggers resets them for the other heroes in the combat, so their once per round gains keep coming.

## Related Pages

- [The Trigger Stack](The-Trigger-Stack)
- [Feature Triggers](Feature-Triggers)
- [Settings Reference](Settings-Reference)
