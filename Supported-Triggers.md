# Supported Triggers

The parser reads every trigger into one or more **events**, each scoped to who it happened to. Almost every event it recognises is now watched: a match reaches the stack and, where the tier allows, holds the game until it is answered. The few that are recognised but not watched yet are listed in [Not Yet Automated](Not-Yet-Automated).

The same events power three kinds of trigger: triggered actions, [feature triggers](Feature-Triggers) written into features, ancestry traits, titles, perks, complications and treasures, and [ability trigger lines](Ability-Triggers) written into an ability's effect.

## Automated

The tier is what a triggered ability gets. A [feature line](Feature-Triggers) you choose to use, a triggered action or one that says you can, always goes on the stack, even on a chat reminder event.

| Event | Tier | Fires when |
|---|---|---|
| `TURN_START` | chat reminder, or holds the turn change | A creature's turn begins |
| `TURN_END` | chat reminder, or holds the turn change | A creature's turn ends |
| `ROUND_START` | chat reminder | A new round begins |
| `USES_ABILITY` | prompts on the stack, or holds the resolution | A creature uses an ability, filtered by keywords, cost, category, target count or whether it deals damage. A trigger that changes the whole ability holds it (see [Trigger Effects](Trigger-Effects#changing-the-whole-ability)) |
| `RESISTS_POTENCY` | chat reminder | A creature is targeted by an ability with a potency |
| `TAKES_DAMAGE` | prompts on the stack | A creature takes damage |
| `DEALS_DAMAGE` | prompts on the stack | A creature deals damage to somebody else |
| `LOSES_STAMINA` | chat reminder | A creature's Stamina goes down for any reason |
| `REGAINS_STAMINA` | chat reminder | A creature regains Stamina |
| `STAMINA_BELOW` | prompts on the stack | Stamina drops below a number the ability names |
| `WINDED` | prompts on the stack | A creature becomes winded |
| `DYING` | prompts on the stack | A hero drops to 0 Stamina or below |
| `DIES` | prompts on the stack | A creature dies: a monster at 0 Stamina, a hero at the negative of their winded value |
| `CONDITION_GAIN` | prompts on the stack | A creature gains a condition, or an effect that ends on a save or at turn end |
| `EFFECT_ENDS` | prompts on the stack | A named effect ends on a creature |
| `GRAB_ENDS` | prompts on the stack | A grab ends: on the watched creature, or, for a grab it holds, on the creature it had (Combat Tools grabs) |
| `SAVING_THROW` | chat reminder | A saving throw is made, succeeds or fails |
| `SPENDS_RECOVERY` | chat reminder | A creature spends a Recovery |
| `GAINS_TEMP_STAMINA` | chat reminder | A creature gains temporary Stamina |
| `GAINS_SURGE` | chat reminder | A hero gains one or more surges |
| `TELEPORTS` | chat reminder | A creature teleports, by a Combat Tools teleport or by moving with the teleport movement action |
| `SIZE_CHANGES` | chat reminder | An effect that changes a creature's size is applied to it |
| `FORM_CHANGES` | chat reminder | A creature changes its form, through an ability it uses or one used on it. Another module lists which abilities change form; with none listed, this never fires |
| `MALICE_SPENT` | chat reminder | The Director spends Malice. The Malice set at the start of combat and cleared at its end does not count |
| `HERO_TOKEN_EARNED` | chat reminder | The heroes earn a hero token |
| `MOVES` | chat reminder | A creature moves through another creature's space, arrives adjacent to one, or enters the space where a creature fell (Death Grasp). Forced movement and Foundry's Displace action do not count |
| `WOULD_TAKE_DAMAGE` | holds the damage | Damage is about to land and something can change it |
| `TARGETED_BY_STRIKE` | locks the roll | A creature is targeted by a strike |
| `TARGETED_BY_ABILITY` | locks the roll | A creature is targeted by an ability that is not a strike |
| `MAKES_STRIKE` | locks the roll | A creature makes a strike |
| `POWER_ROLL` | locks the roll | A power roll is about to be made |
| `POWER_ROLL_RESULT` | holds the resolution, or prompts on the stack | A power roll comes up on a tier the ability names |
| `FORCE_MOVED` | holds the forced movement | A creature is pushed, pulled or slid |
| `FORCE_MOVES` | holds the forced movement | A creature force moves something else |
| `FALL_START` | holds the fall | A creature starts to fall (Combat Tools falls). A trigger worded "is force moved or falls" watches both |

`POWER_ROLL_RESULT` covers a trigger that names an outcome outright, such as "obtains a tier 1 outcome". It can be asking about either side of the roll: Ram's Defiance asks about the creature being struck, while Courtesy Call and Wasn't Aiming For You ask about whoever made the roll. Which tier it lands in depends on the ability's effect, and is covered in [Automation Tiers](Automation-Tiers).

`WOULD_TAKE_DAMAGE` is rarely written on an ability directly. It is what a `TAKES_DAMAGE` trigger is **upgraded to** when the ability's effect halves or blocks that damage, because the damage has to be caught before it lands rather than corrected afterwards. See [Trigger Effects](Trigger-Effects).

A trigger written as "winded or dying" listens for both `WINDED` and `DYING`.

Only creatures on the same scene as the creature that set off a trigger can answer it.

## Who dealt the damage

Damage triggers that care who dealt the damage, such as "an enemy within 5 squares of you deals damage to you", check the dealer: that they're the right kind of creature and close enough. A trigger that answers the dealer, like a retaliation, waits until the dealer is known and is aimed at them.

That only works when the damage knows where it came from. A monster's free strike posts its damage as a chat message for this reason (the **Free Strike Messages** setting), and when minions free strike together, every one of them counts as a dealer. If more than one dealer could be answered, the entry asks you to choose.

A chat reminder is the floor, not the ceiling. A feature trigger that spends an action or says "you can", and a derived trigger ability that carries Combat Tools buttons, go on the stack with Use and Decline for every event, because there is a decision to make or an effect to apply.

## Qualifiers

Most triggers carry conditions on top of the event: "within 5 squares", "with a melee ability", "while winded", "a creature judged by you". The parser turns each one it recognises into a **checked** qualifier that the match has to pass. A phrase it can read but cannot check yet is kept as **shown only**: it appears in the [trigger builder](The-Trigger-Builder) so you can see it, but it does not stop the trigger from firing.

A trigger that names damage types, such as "damage that isn't untyped", never fires on untyped damage.

A turn start trigger can name conditions: "starts their turn while bleeding or weakened" only fires for a creature that has one of them.

## Scopes

Every clause is scoped to who the event happened to:

| Scope | Meaning |
|---|---|
| `SELF` | The ability's own owner |
| `ALLY` | An ally of the owner |
| `ENEMY` | An enemy of the owner |
| `ANY` | Any creature |
| `SELF_OR_ALLY` | The owner or an ally |
| `GROUP` | Creatures of a named group, such as "a high elf" or "an undead" |
| `TARGET` | The creature an ability line watches, such as "the target" |

A scope the parser cannot resolve marks the trigger as unrecognised rather than guessing, because a trigger scoped to the wrong creature is worse than one that admits it does not know.

## Related Pages

- [Not Yet Automated](Not-Yet-Automated)
- [Automation Tiers](Automation-Tiers)
- [Feature Triggers](Feature-Triggers)
- [Ability Triggers](Ability-Triggers)
- [Trigger Effects](Trigger-Effects)
