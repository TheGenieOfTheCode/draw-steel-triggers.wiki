# Automation Tiers

Not every trigger needs to be automated to the same depth, the deciding factor is **whether the game has to stop and wait**.

If a trigger happens before the "action" like at the start of a turn, then it's good enough to give a reminder to the user. If a trigger deals with damage taken or especially a power roll, it's far more useful to pause and resolve the trigger. 

The latter is what inspired me to create this module, as it often feels like cheating to sheepishly ask the gm if you can impose a bane after you saw the result and know it would be useful, but in reality the mechanics of wanting to keep things going makes manual resolution and timely responses a pain.

There are eight tiers of automation in the module, from least to most invasive they are:

| Tier | What it does | Example event |
|---|---|---|
| **chat reminder** | Whispers the owner a reminder. | `TURN_START`, `TURN_END`, `ROUND_START`, `REGAINS_STAMINA` |
| **prompts on the stack** | Goes on the stack without holding up any action. | `TAKES_DAMAGE`, `DIES`, `WINDED_OR_DYING`, `CONDITION_GAIN`, `EFFECT_ENDS`, `GRAB_ENDS`, `STAMINA_BELOW` |
| **locks the roll**[^1] | The power roll pauses before it is made, so an edge or bane can still change it. | `TARGETED_BY_STRIKE`, `TARGETED_BY_ABILITY`, `MAKES_STRIKE`, `POWER_ROLL` |
| **holds the damage** | Incoming damage stops before it lands, so it can be halved or blocked. | `WOULD_TAKE_DAMAGE` |
| **holds the resolution after the roll**[^1][^2] | The roll has already happened; its damage and effect apply buttons lock until post-roll triggers are resolved. | `TARGETED_BY_STRIKE`, `TARGETED_BY_ABILITY` worded post-roll, `POWER_ROLL_RESULT` on a named tier, `POWER_ROLL` used after seeing the outcome, `USES_ABILITY` on a trigger that changes the whole ability |
| **holds the forced movement** | The movement stops before the token moves, so it can be reduced, boosted, raised or lowered, or redirected. | `FORCE_MOVED`, `FORCE_MOVES` |
| **holds the fall** | The fall stops before it lands, so it can be shortened, raised or lowered, made safe or stopped. | `FALL_START` |
| **holds the turn change** | A creature's activation waits while an ability that can take the turn instead is decided. A use puts the activation back and the chosen creature acts now. | `TURN_START` and `TURN_END` on the turn takers: Hesitation is Weakness, Prescient Grace, Fulfill Your Destiny, Time Loop, Arrestor Cycle, Do Not Hesitate in the Wode and Wode Sickness, and the end of turn line of any ability whose target "can take their turn immediately after yours" |

[^1]: Two tiers share the same events. **Locks the roll** and **holds the resolution** both come from `TARGETED_BY_STRIKE` and `TARGETED_BY_ABILITY`; what separates them is *when* the trigger says it fires. A trigger worded "when a creature targets you" can act before the roll, so the roll locks. One worded "when you are struck by" only happens afterwards, so the roll goes ahead and the trigger owner can make an informed decision by RAW. There is no `RESOLUTION` event to look for; a trigger that names a tier outright, such as "obtains a tier 1 outcome", arrives as `POWER_ROLL_RESULT` and lands in the same tier.

[^2]: **Not every post-roll trigger holds anything.** The hold exists so a decision can still change the strike, by redirecting it, halving it, or adding an edge or bane to the roll. A trigger whose effect never touches the strike has nothing to change: Ram's Defiance answers a tier 1 outcome by shifting and making a roll of its own, which the strike never feels. Those resolve **after** the strike, and go on the stack as an ordinary prompt with nothing locked. The consensus reading is that a trigger resolves once the event it answers has concluded, and this follows it. The one thing it costs is a creature killed by the strike, which never gets to act at all; if your table rules the other way, **Hold Every Post-Roll Trigger** in [Settings](Settings-Reference) puts them back on the hold.

## The badge

Every triggered ability carries a badge on its sheet reporting which tier it reached:

| Badge | Level | Meaning |
|---|---|---|
| Green | **Fully automated** | Every clause automated |
| Gold | **Partially automated** | Some clauses automated |
| Grey | **Not automated yet** | Parsed successfully, but on the to do list |
| Purple | **Unrecognized trigger** | The sentence could not be parsed |
| Blue | **Manual trigger override** | Automatic detection replaced |

Hover it for the detail, which names each clause, its scope, and if it's yet to be automated.

## Which tiers need which modules

**Draw Steel: Combat Tools is recommended, not required.** It performs forced movement and falls, so without it the forced movement and fall tiers have nothing to hold and those triggers drop to prompting on the stack. It also supplies the state behind a few triggers that key off its own tracking, such as being Marked; those cannot be seen at all without it. Triggers that change the potency of the triggering chat message's effects, or supply a roll change when used, need Combat Tools 1.2.5 or newer to show and apply the change on the chat message. Triggers that change the whole ability, re-tier a held row, halve a whole strike on a Spend or add damage of another type need Combat Tools 1.2.7 or newer.

**On Draw Steel 1.2, Combat Tools makes the changes on the chat message.** Every change a trigger makes to an ability's chat message goes through Combat Tools there, including roll changes, potency changes, damage bonuses, halving the strike, re-tiering, take back and squad damage. Without it, the holds still happen and held damage still lands, but those changes are made by hand.

**Draw Steel: Target Damage is recommended on Draw Steel 1.1 only.** On 1.1, damage applied through it sets off damage triggers and roll changes, and its damage rows are what the resolution hold locks. On Draw Steel 1.2, the hold locks the system's own apply buttons and shows **Triggers Pending** on the chat message, so leave Target Damage off there.

Every tier except the fall can also be switched off independently in the [settings](Settings-Reference), which is the dial to reach for if a table finds the holds too intrusive. Turning one off does not disable those triggers, it drops them to prompting instead.

## What a prompted trigger is handed

A trigger that reaches the stack does not arrive empty. When it is used, two things go with it.

**The creature that set it off is targeted.** Whatever you had targeted is put back once the ability has posted, so your own targeting is borrowed rather than rearranged.

**The damage that set it off is passed to Combat Tools**, where an authored effect can use it as `@triggerDamage`. That is how the Talent's Feedback Loop deals half the triggering damage without anybody working it out or typing it in. Combat Tools asks for the number when the same ability is used by hand; used from the stack it never asks.

## Related Pages

- [How Triggers Work](How-Triggers-Work)
- [Supported Triggers](Supported-Triggers)
- [Settings Reference](Settings-Reference)
