# Draw Steel: Triggers

Triggered actions are one of the main parts of Draw Steel that benefit from a digital bookkeeper. They fire in the middle of somebody else's turn, on conditions people might rush through to keep things going, and the window to use one manually thus closes quickly. This module watches for the conditions, tells the right player their ability is relevant, and where it needs to, it **holds the game still until they answer**.

It reads the trigger text already written on every ability. There is nothing to configure for an ability to be noticed.

## What it does

**Watches.** Every triggered ability on the board is parsed into a condition. When something happens that satisfies one, the module knows.

**Offers.** The ability goes on the **Trigger Stack** with Use and Decline, in front of the person who owns it, not the Director.

**Waits, where it matters.** A trigger that halves incoming damage is no use after the damage has landed. So the module holds the damage, the roll, the resolution, the forced movement or the fall until the decision is made, then applies the outcome.

**Tracks.** It knows when a combatant has spent their triggered action and stops offering the ones they cannot use.

**Groups.** Minions in a squad that answer the same moment share one entry and act together.

## Where to start

- [Installation](Installation), which is short, and says what the optional modules unlock.
- [How Triggers Work](How-Triggers-Work) for the mental model. Worth ten minutes.
- [Supported Triggers](Supported-Triggers) for what is automated today, and [Not Yet Automated](Not-Yet-Automated) for what is not.
- [Feature Triggers](Feature-Triggers) and [Ability Triggers](Ability-Triggers) for the triggers hiding in features and in other abilities' text.
- [The Trigger Builder](The-Trigger-Builder) for fixing a trigger the module read wrong.

## Related Pages

- [The Trigger Stack](The-Trigger-Stack)
- [Automation Tiers](Automation-Tiers)
- [Trigger Effects](Trigger-Effects)
- [Heroic Resource Gains](Heroic-Resource-Gains)
- [Settings Reference](Settings-Reference)
