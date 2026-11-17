# The Trigger Stack

The stack is where triggers wait for an answer. Open it from the token controls with the layered icon, or click a trigger badge on a token.

It opens beside the chat. Drag it anywhere and it stays there: when it grows past the bottom of the screen it moves up just enough, and goes back to your spot when it shrinks.

## The stack button

The layered icon glows while the stack has anything on it, and shows a count of the triggers waiting for a decision. Things a trigger is holding, such as a roll or some damage, are not counted. Reduced motion stops the glow from pulsing.

When a strike's damage and effects are held after its roll, its chat message shows **Triggers Pending**. Click that banner, or one of the held buttons, and the stack opens with the triggers holding it highlighted. Held damage and held forced movement buttons on a chat message do the same.

## Trigger badges

When a token gets a trigger, a badge appears over it in its owner's colour. Click the badge and the stack opens at that entry and highlights it. With several triggers waiting on one token, the badge shows how many, and counts down as they are decided. It follows the token if the token moves, and disappears once all of its triggers are decided.

With badges on, the stack stays closed until you open it, so a new trigger never covers the map. Turn off **Badges Instead of Opening the Stack** to have the stack open itself as well, or turn off **Trigger Badges on Tokens** to go back to the stack opening itself with no badges. **Fade Trigger Badges** makes each badge fade a few seconds after it appears instead of staying. All three are per person.

On a big map a badge can be off screen. Turn on **Pan to New Triggers** and the map pans to a new trigger you can decide: your own heroes' triggers as a player, the Director's as the Director. Triggers that appear together get one pan to the middle of them, and nothing moves if they are already on screen.

## Entries

**Pending** entries are waiting for a decision. Each names the ability, its owner, and what set it off.

**Held** entries are pending entries that are also holding something still: a roll, some damage, a resolution, a forced movement or a fall. These are the ones worth answering quickly, because the table is waiting.

Everyone sees the entries they can act on. The Director sees all of them. The list scrolls when it runs long.

Each entry has a coloured rail on its left. A hero's entry uses the colour of the player who owns that hero, with a solid rail. A Director entry uses the Director's colour, with a split rail and squarer corners, so the two sides read apart at a glance.

New entries slide in one at a time, and resolved ones slide out, so you can see what changed. Reduced motion turns this off.

## What a trigger does

Chips under an entry say what using it would do, before you choose. A gold chip is something the trigger itself does, such as **Holds Damage**, **Half Damage**, **Power Roll** or **Changes the roll**. A purple chip with a wand is an effect Combat Tools applies when the trigger is used, such as a push with its distance or damage with its amount. A monster's free strike shows its damage, multiplied for a minion group. A dashed **Manual** chip means the effect needs reading; click it to open the ability.

## Held things sit under their holders

When a trigger holds something, the held item sits under it, indented, with a line joining them. One trigger can hold several things, and they all nest under it. While a trigger is still choosing what it answers, the lines to everything it might hold are dotted.

## Order

Player entries come first, then Director entries, then locked entries, so what can be answered now is always at the top. Within that, an entry that holds something sits above what it holds.

## Use and Decline

**Use** resolves the ability and applies its effect to whatever was held. **Decline** lets the held thing carry on untouched.

Declining is not the same as ignoring. A declined trigger releases its hold immediately, so declining promptly keeps play moving.

An ability that targets **Self** is aimed at its owner while it's used, then whatever you had targeted comes back.

Undoing a used trigger gives it back. Delete its chat message, or undo everything it applied (its damage, its effects and any forced movement), and its owner gets the triggered action back, along with a once per round or once per encounter use, while that round or encounter lasts. A **Trigger Use Undone** message says what came back. Applying it again spends them again.

When a used trigger has already changed held damage, such as halving it, the result is applied straight away instead of opening the damage window. Turn off **Skip the Held Damage Window** to always confirm the final amount yourself.

A forced movement that a trigger is holding shows **Triggers Pending** on its chat row, so nobody presses it twice while the stack decides. The row goes back to normal, or shows as applied, once the hold ends.

A used trigger can take a moment to finish, for example while its owner picks a new target. Until it has, the held item stays on the stack marked as being resolved: a held forced movement until the move has landed, and a held strike until its new target is set.

## Player triggers go first

Director triggers wait for the player triggers that came up at the same moment. Until those are decided, a Director entry from that moment is locked, and its tooltip says why. A Director trigger from a different moment is not held up. The Director can shift-click a locked Use to go anyway.

## Triggered more than once

A trigger that fires several times at once, for example a Fury's Lines of Force answering a push that hit five creatures, appears once, not five times. Its entry offers **Target & Use** and shows the faces of every creature that set it off. Pick the one it answers, or press the dice beside the button (**Target Random**) to skip the picker and let chance decide. Everything it is not answering goes ahead untouched, and declining releases all of them. For a forced movement trigger, the movements it is not answering wait until its own movement has landed, then go ahead untouched.

## Minion groups

Minions in the same squad that set off the same trigger at the same moment share one entry instead of one each, so six Swiftpaws answering one hit is a single line. Use it and they act together. A group free strike posts one message with a damage pill for every minion, since minions that free strike the same target together deal their damage as one instance (Free Strike Together, *Monsters* p. 9). Turning a pill off takes that minion out.

<img src="https://raw.githubusercontent.com/TheGenieOfTheCode/draw-steel-triggers/main/images/ready-rodent.gif" alt="A Radenwight Bruxer damages a Dwarf Fury. The Radenwight Swiftpaws' Ready Rodent appears on the Trigger Stack as one entry for the whole group, and using it makes their free strikes together.">

A minion can see more than one creature set off its trigger, for example when it stands next to both heroes an area ability just hit. That minion leaves the group and gets its own entry with **Choose Target**. Pick a creature and it joins the group acting against that one, or starts that group if there isn't one yet. The dice beside the button picks one at random.

While any minion is still choosing, the group entries for that trigger are locked, so nobody strikes before their group is complete. The Director can shift-click a locked Use to go anyway.

## The decision timer

Off by default. With it on, an entry that nobody answers auto-declines once the grace period passes, so a player away from the keyboard cannot stall the table. Choosing Use grants the rest of the group fresh time rather than racing the same clock.

The grace period is also what releases a hold (a roll, damage or other result) if a trigger is used but its ability never posts. Cancelling the ability's dialog releases the hold straight away instead. Either way, the trigger is recorded as declined.

## Surviving a reload

Players and assistant Directors can reload mid-decision: the stack comes back with its entries, the roll still locked, the damage still held.

The stack itself lives on the active Director's client, so if that client reloads or crashes, the pending triggers go with it. Nothing is applied behind your back: when it loads again, any damage that was being held goes back to unapplied with its Apply button ready, and held forced movement rows can be pressed again. Apply them by hand once you've decided what the triggers would have done.

## Clearing the stack

The Director has a **Clear Trigger Stack** button at the top of the window, beside **Toggle Triggers List**. It dismisses every pending entry at once, which helps when a misclick or an abandoned encounter left a pile behind. It's greyed out while the stack is empty.

Ending a combat clears its pending entries on its own. If another combat is still running, only the entries from the one that ended go.

## Snooze

Snoozing stops a trigger being offered for a while, without turning it off for good. Each person snoozes for themselves: a player's snooze covers their own heroes, and the Director's covers the creatures no player owns.

**From a stack entry.** The bell at the end of an entry's title snoozes that trigger. The entry stays where it is, so you still answer it; it just isn't offered again until the snooze ends. On a minion group, the bell snoozes it for every minion in the group. Press the bell again to wake it.

**From the triggers list.** **Toggle Triggers List** opens **Triggers on Hand** beside the stack, listing every trigger that can fire for each creature in the fight. Each trigger has a bell, each creature has a bell that snoozes all of its triggers, and the bell at the top snoozes everything for you. Click a trigger's name to open it.

The list leaves out triggers that can never fire: events Triggers does not watch yet, triggers it could not read, and feature lines too unclear to match. Chat reminder triggers stay, because snoozing one silences its reminder.

**Parts of a trigger.** A trigger with more than one part that can fire lists each part under it, with its own bell. Snoozing a part stops only that part: a trigger that fires on both turn start and forced movement can be snoozed for turn start and still come up when the creature is pushed. A part's bell only ever sets or clears that part's own snooze, never the creature's bell or the bell at the top.

Every bell, part bells included, asks how long: until the start or end of that creature's next turn, the end of this round, the end of the encounter, 10 or 30 minutes, or until you turn it back on.

The list's filter matches names by default. Put words in 'single quotes' to search trigger text, and in "double quotes" to search what the trigger does.

## Triggered actions

A creature gets one triggered action a round. Once it uses one, its other triggered actions stop being offered until the next round; free triggered actions are still offered.

With Draw Steel: Combat Tools and its triggered action tracker on, Combat Tools' **Unspent Triggered Action** effect shows this on each creature. Without it, Triggers adds its own **Unspent Triggered Action** effect, with a yellow stone icon, at the start of combat. It switches off when the creature uses a triggered action, comes back at the start of each round, and is removed when combat ends.

## Who resolves it

The **active Director** resolves the stack, the highest-ranked Gamemaster online. Other Gamemasters are assistants: they can use a trigger their own creature owns, but arbitration belongs to one seat. See [How Triggers Work](How-Triggers-Work#who-arbitrates).

## Related Pages

- [How Triggers Work](How-Triggers-Work)
- [Automation Tiers](Automation-Tiers)
- [Feature Triggers](Feature-Triggers)
- [Heroic Resource Gains](Heroic-Resource-Gains)
- [Settings Reference](Settings-Reference)
