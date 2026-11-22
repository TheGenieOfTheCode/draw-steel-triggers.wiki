# Ability Triggers

Some abilities are not triggered actions, yet carry a sentence that works like one. Judgement says "whenever a creature judged by you..." A Tactician's mark pays off when a marked creature is hit. A monster ability says "until the end of the encounter, whenever..." These sentences are **ability trigger lines**, and Triggers watches them the same way it watches [feature lines](Feature-Triggers).

Triggered and free triggered abilities are not read this way. They already have a trigger field, and [How Triggers Work](How-Triggers-Work) covers them.

## How lines are found

Triggers reads the ability's effect text and picks out sentences built like a trigger: "whenever", "when", "each time", "the first time", or a sentence that lets you use a triggered action. The part before the comma becomes the trigger and the rest becomes the effect. Limits written in the sentence, such as "once per round", become the line's limit.

A sentence that only describes the ability itself, such as one about "this ability" or "while using this", is skipped.

A short curated list fixes the reading of specific abilities, drops sentences that only look like triggers, and marks some as Later when they need something Triggers cannot track yet.

Ability lines are part of **Feature Triggers**: turn that setting off and they stop too. Like feature lines, each one gets a coin in the text that opens it in [the trigger builder](The-Trigger-Builder). On a monster, only the Director sees the coins.

## When a line is live

A line in an ability is not always on. It only listens while the ability is doing something, and there are four ways that happens.

### After you use it

When the ability applies no effect of its own, the line goes live once you use the ability and stays live for as long as the text says: until the end of your turn, the start or end of your next turn, the end of the round, or the end of the encounter. When the text names no duration, it lasts until the end of the encounter.

Each use is recorded as an effect on the user, named after the ability. Its description says how long Triggers watches the ability. Disable or delete that effect to stop the line early. Using the ability again replaces the old record, and the record is cleared when the combat is deleted. Uses are only recorded during a combat that has started.

If the text adds "or until you are dying", the line also stops while the hero is dying.

When the line speaks of "the target", only the creatures you targeted on that use count.

### While its effect is active

When the ability applies an effect and the line names no particular creature, the line is live while that effect is active on anyone: you, a combatant, or a token on the scene. End the effect and the line goes quiet.

Some abilities put a **tracker** on their user instead, an effect that marks the benefit as running, like the ones on Draw Steel: Combat Tools' enhanced Tactician abilities. Then the tracker decides: every line of the ability is live while the tracker is active on you, and only then. A tracker takes the place of the record of a use, and never counts as a mark or as the ability's effect on a creature.

### While the creature carries the effect

When the line names "the target", "a target", or a creature "under this effect", the creature in question must carry the ability's effect. That is the creature the event happened to, the creature that was damaged, or the targets of the ability that set it off.

### Marked by you, judged by you

When the line says "marked by you", "judged by you", or "you've marked", the creature it names must carry your mark or your judgement. That counts an effect from any of your abilities that applies it, and the judgement or mark Draw Steel: Combat Tools tracks for you. When the ability itself is the one that places the mark, the line is live as long as some creature carries it.

## Taking the next turn

An ability that says its target "can take their turn immediately after yours" gets an end of turn line. When your turn ends, the line holds the turn change and goes on the stack. Use it and the creature you targeted with that ability takes their turn now, if they haven't acted this round. When the ability had no target or more than one, you activate the right creature by hand. **Turn Interrupts** must be on for the hold.

## Areas and zones

Lines about an area, zone, wall or aura are parked for now: they are not watched and do not become derived abilities. Placed areas need tracking that Triggers does not do yet, so they wait for a later update.

Aura abilities are the exception: their area lines go live after you use the ability, and only creatures inside the aura's distance count.

## Malice abilities

A line in a Malice ability only goes live after the ability is used. Malice features are shared, so any copy of the same Malice feature on any combatant can make it live for every monster that has it.

A line that watches another creature fires once per event, not once per copy. A line about the monster itself can still fire for each monster.

## Lines in a Spend effect

Some lines sit inside the ability's Spend text: pay the extra resource and you get the trigger. Such a line only fires when that Spend was paid on your latest use of the ability. Use it without paying and the line stays quiet.

## Distance and line of effect

When a line names a distance, such as "within 5 squares" or "adjacent", the creature it reaches must be inside it. A line that says "within distance of" one of your abilities uses that ability's distance, and a line that just says "while you're within distance" uses the distance of the ability it is written in.

With **Require Line of Effect** on, a line that reaches another creature at a distance also needs line of effect to it, as targeting does. Turn the setting off to check distance only.

## Derived trigger abilities

With **Derived Trigger Abilities** on, each ability line becomes its own triggered ability on the actor, just like a feature line. Edit one to correct it; delete one to ignore that trigger.

A derived ability still follows its source line: it is only offered while that line is live. When the effect text says to use "this ability", or to mark or judge a new target, the derived ability links to a macro that uses the original ability.

With **Link Derived Triggers in Chat** on, the original ability's chat message shows each derived trigger as a link instead of its full text. A line that opens with "Additionally" counts too, and a list of choices after a line ending in a colon moves into the link with it.

## Related Pages

- [Feature Triggers](Feature-Triggers)
- [How Triggers Work](How-Triggers-Work)
- [The Trigger Stack](The-Trigger-Stack)
- [The Trigger Builder](The-Trigger-Builder)
