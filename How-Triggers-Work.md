# How Triggers Work

Four steps: read, match, offer, apply.

## 1. The trigger text is read

Every triggered ability already carries a sentence in its trigger field. The module parses that sentence into one or more **clauses**, each holding:

- an **event**, what happened, such as `TAKES_DAMAGE` or `FORCE_MOVED`
- a **scope**, who it happened to: self, an ally, an enemy, any creature
- **qualifiers**, the conditions attached, such as "within 5 squares"

So *"The target takes damage or is force moved"* gets parsed as two clauses carrying two separate events, scoped to the ability's target.

Triggered abilities are not the only source. Trigger sentences written into features, ancestry traits, titles and treasures are read the same way (see [Feature Triggers](Feature-Triggers)), and so are the "whenever" lines inside other abilities (see [Ability Triggers](Ability-Triggers)).

The parser is built around the abilities in Draw Steel: Heroes and Draw Steel: Monsters, so any ability in future releases built with similar wording should automatically function out of the box.

In the event of novel phrasing, the badge next to the field will indicate the parser has failed. You can still assign clauses with the [trigger builder](The-Trigger-Builder), something you can do even when the trigger is parsed but your house rules or homebrew disagree, and the manual clauses win out.

## 2. Something happens, and it is matched

The module watches the events it knows about. When one fires it checks every triggered ability from an active combatant on the same scene for a clause that matches the event, the scope and the qualifiers, and whose owner still has a triggered action to spend.

## 3. It goes on the stack

A successful match lands on the [Trigger Stack](The-Trigger-Stack) with **Use** and **Decline**, in front of whoever owns the ability (as well as dismiss for the Director). These are available to the owner of the actor, as well as the Director in general.

Whether the game waits at this point is what [Automation Tiers](Automation-Tiers) is about, and it depends on what the trigger does. A trigger that just reminds you of something can be answered whenever. A trigger that halves incoming damage or changes forced movement is important to stop in advance if the decision would affect future outcomes and other decisions.

## 4. The outcome is applied

Use resolves the ability and applies its effect to the thing that was held: the damage is halved before it lands, the roll gains its bane before it is rolled, the forced movement is shortened before the token moves. Decline/Dismiss lets the held thing carry on untouched.

## Who arbitrates

One Director resolves the stack: the **Primary Director**, set in Draw Steel: CTLib's settings and shared by every Draw Steel module, so the same Director runs Combat Tools, Death Tracker and Triggers. The first Director to load claims the seat and it can be reassigned at any time.

Every other Gamemaster is an assistant. They can still **use** a trigger their own creature owns; they do not arbitrate. This matters because two Directors both trying to resolve the same stack is what the setting exists to prevent.

## Related Pages

- [The Trigger Stack](The-Trigger-Stack)
- [Automation Tiers](Automation-Tiers)
- [Supported Triggers](Supported-Triggers)
