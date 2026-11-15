# Trigger Effects

A trigger has two halves: **when it fires**, which is the trigger text, and **what it does**, which is the effect. This page covers the effects the module understands, and which abilities use them.

The tables come from a sweep of the compendium on 2026-09-04 and cover the 93 triggered abilities whose effect changes damage or a roll. Links go to the Steel Compendium where the statblock path is unambiguous.

## Damage modifying

These halve, reduce or block the triggering damage, so the damage is **held before it lands** rather than applied and corrected afterwards. Their `TAKES_DAMAGE` clause is upgraded to `WOULD_TAKE_DAMAGE`, which is what puts the damage on hold.

<img src="https://raw.githubusercontent.com/TheGenieOfTheCode/draw-steel-triggers/main/images/resist-the-unnatural.gif" alt="A Bugbear Channeler's area ability hits three heroes. The Human Null's damage is held under Resist the Unnatural on the Trigger Stack, and using it halves the damage before it lands.">

| Ability | Owner | Event | Trigger text |
|---|---|---|---|
| Skitter | [Arixx](https://steelcompendium.io/compendium/main/Bestiary/Monsters/Monsters/Arixx/Statblocks/Arixx/) | TAKES_DAMAGE | The arixx takes damage. |
| Armor of Corpses | Ashen Hoarder | TAKES_DAMAGE | The ashen hoarder takes damage. |
| Shadow Veil | Bugbear Channeler | TAKES_DAMAGE | An ally within distance takes damage. |
| Pain Absorption | [Chimeron](https://steelcompendium.io/compendium/main/Bestiary/Monsters/Monsters/Chimeron/Statblocks/Chimeron/) | TARGETED_BY_STRIKE | The chimeron is targeted by a damage-dealing strike. |
| Devilish Charm | Devil Adjudicator | TARGETED_BY_STRIKE | A creature targets the adjudicator with a strike. |
| Devilish Charm | Devil Jurist | TARGETED_BY_STRIKE | A creature targets the jurist with a strike. |
| Devilish Charm | Devil Legate | TARGETED_BY_STRIKE | A creature targets the legate with a strike. |
| Devilish Charm | Devil Magistrate | TARGETED_BY_STRIKE | A creature targets the magistrate with a strike. |
| Your Weapon Is Useless | Dwarf Marauder Lord | MAKES_STRIKE | A creature makes a melee strike against the target. |
| Intercepting Shield | Dwarf Shieldwall | MAKES_STRIKE | A creature makes a strike against an ally adjacent to the shieldwall. |
| Break Armor | Force of Earth | TAKES_DAMAGE | The force takes damage. |
| Dissipate | Fossil Cryptic | TAKES_DAMAGE | The cryptic takes damage. |
| Shriek | [Ghost](https://steelcompendium.io/compendium/main/Bestiary/Monsters/Monsters/Ghost/Statblocks/Ghost/) | TARGETED_BY_STRIKE | A creature within distance targets the ghost with a strike. |
| Zephyr Feint | [Griffon](https://steelcompendium.io/compendium/main/Bestiary/Monsters/Monsters/Griffon/Statblocks/Griffon/) | TAKES_DAMAGE | The griffon takes damage |
| Parry! | Human Blackguard | MAKES_STRIKE | A creature makes a strike against the blackguard or an ally  adjacent to them. |
| Testudo! | Kobold Centurion | TARGETED_BY_STRIKE | A creature uses an ability that targets the centurion or an ally  of the centurion within distance. |
| Stalker's Afterimage | [Lightbender](https://steelcompendium.io/compendium/main/Bestiary/Monsters/Monsters/Lightbender/Statblocks/Lightbender/) | TAKES_DAMAGE | The lightbender takes damage from a strike. |
| Striking Afterimage | Lightbender Pouncer | TAKES_DAMAGE | The pouncer takes damage from a strike. |
| Adaptability | Lord Syuul | TAKES_DAMAGE | Lord Syuul takes damage that has a damage type. |
| Break Armor | Marble Stone Giant | TAKES_DAMAGE | The marble stone giant takes damage. |
| Field Collapse | [Meteor Dragon](https://steelcompendium.io/compendium/main/Bestiary/Monsters/Monsters/Meteor%20Dragon/Statblocks/Meteor%20Dragon/) | TAKES_DAMAGE | The dragon takes damage from an ability while the area of their Voidshroud Wyrmscale Aura is 2 or more. |
| Meat Shield | [Mindkiller](https://steelcompendium.io/compendium/main/Bestiary/Monsters/Monsters/Mindkiller/Statblocks/Mindkiller/) | TAKES_DAMAGE | The mindkiller takes damage. |
| Armor of the Ancients | Phrrygalax the Subduer | TAKES_DAMAGE | Phrrygalax takes acid, cold, corruption, fire, lightning, or poison damage. |
| Mind Requital | Rival Talent | TAKES_DAMAGE | A creature deals damage to the talent. |
| Precognitive Shift | Rival Talent | TAKES_DAMAGE | A creature deals damage to the talent. |
| Precognitive Shift | Rival Talent | TAKES_DAMAGE | A creature deals damage to the talent. |
| Psionic Retribution | Rival Talent | TAKES_DAMAGE | A creature deals damage to the talent. |
| Trick of the Eye | Shadow Elf Knightfell | MAKES_STRIKE | An enemy within distance makes a strike against the target. |
| Spirit Form | Soulbinder Psyche | MOVES | An enemy moves within 2 squares of Psyche. |
| Buss Buffer | Time Raider Cannonfall | TAKES_DAMAGE | A creature damages the cannonfall with a ranged or area ability. |
| Adaptability | Voiceless Talker Evolutionist | TAKES_DAMAGE | The evolutionist takes damage that has a damage type. |
| Skitter | [War Spider](https://steelcompendium.io/compendium/main/Bestiary/Monsters/Monsters/War%20Spider/Statblocks/War%20Spider/) | TAKES_DAMAGE | The spider or any ally riding the spider takes damage. |
| In All This Confusion | *class or origin* | TAKES_DAMAGE | You take damage. |
| Inertial Absorption | *class or origin* | TAKES_DAMAGE | Another creature damages you using an ability. |
| Inertial Shield | *class or origin* | TAKES_DAMAGE | You take damage. |
| Instant Retaliation | *class or origin* | TAKES_DAMAGE | A creature deals damage to the target. |
| Intercede | *class or origin* | MAKES_STRIKE | A creature makes a strike against the target. |
| Night Watch | *class or origin* | TAKES_DAMAGE | The target takes damage from another creature’s ability while you are hidden. |
| Parry | *class or origin* | TAKES_DAMAGE | A creature deals damage to the target. |
| Resist the Unnatural | *class or origin* | TAKES_DAMAGE | You take damage that isn't untyped |
| Shield Block | *class or origin* | TAKES_DAMAGE | The mentor takes damage from a strike while within distance. |
| Skin Like Castle Walls | *class or origin* | TAKES_DAMAGE | The target takes damage. |
| Synaptic Anchor | *class or origin* | TAKES_DAMAGE | The target takes damage from another creature’s ability while in the area of your Null Field ability. |
| Unearthly Reflexes | *class or origin* | TAKES_DAMAGE | You take damage. |
| Withdraw | *class or origin* | TAKES_DAMAGE | The animal takes damage |

## Roll modifying

These change the triggering power roll, usually an edge or a bane. They need the roll to pause before it is made, which is the **lock** tier.

When the roll goes ahead, it goes against the creatures it was held against, even if using a trigger meanwhile targeted someone else.

A trigger that only negates a bane, such as **Master of Arms**, is offered only when the roll has a bane to negate: one from the system, or one Draw Steel: Combat Tools adds, such as Cover. Using it takes that bane away with a **−1 Bane** modifier where the bane is, rather than adding an edge.

| Ability | Owner | Event | Trigger text |
|---|---|---|---|
| Is This What They Taught You? | [Ajax the Invincible](https://steelcompendium.io/compendium/main/Bestiary/Monsters/Monsters/Ajax%20the%20Invincible/Statblocks/Ajax%20the%20Invincible/) | MARKED | A creature within distance marks Ajax. |
| Is This What They Taught You? | Ajax the Leader | MARKED | A creature within distance marks Ajax. |
| Envious Imitation | [Bredbeddle](https://steelcompendium.io/compendium/main/Bestiary/Monsters/Monsters/Bredbeddle/Statblocks/Bredbeddle/) | TARGETED_BY_STRIKE | A creature targets the bredbeddle with a ranged strike. |
| Explosive Reaction | [Corrosive Pool](https://steelcompendium.io/compendium/main/Bestiary/Monsters/Monsters/Corrosive%20Pool/Statblocks/Corrosive%20Pool/) | TAKES_DAMAGE | The pool takes fire damage. |
| Devilish Suggestion | Devil High Judge | TARGETED_BY_STRIKE | A creature targets the magistrate with a strike. |
| Fuel the Fire | Fire Giant Chief | MAKES_STRIKE | A fire giant ally within distance makes a strike. |
| Emergency Beacon | Fire Giant Lightbearer | TAKES_DAMAGE | The lightbearer takes damage. |
| Frozen Retribution | Frost Giant Storm Hurler | TARGETED_BY_STRIKE | The storm hurler is targeted by a ranged strike. |
| Slippery Surface | [Frozen Pond](https://steelcompendium.io/compendium/main/Bestiary/Monsters/Monsters/Frozen%20Pond/Statblocks/Frozen%20Pond/) | ZONE_ENTER | A creature or object enters a square of the frozen pond without shifting |
| Exploit Opening | Giant Hawk | TURN_START | A human's turn starts |
| Knocking Heads | Giant Zombie | CONDITION_GAIN, TURN_START | The giant zombie grabs two creatures or objects, or starts their turn with two creatures or objects grabbed. |
| You Ain't Getting Away | Hill Giant Clobberer | MOVES | A creature within distance moves or shifts away from the clobberer. |
| Exploit Opening | Human Apprentice Mage | TURN_START | A human's turn starts |
| Exploit Opening | Human Archer | TURN_START | A human's turn starts |
| Exploit Opening | Human Bandit Chief | TURN_START | A human's turn starts |
| Exploit Opening | Human Blackguard | TURN_START | A human's turn starts |
| Exploit Opening | Human Brawler | TURN_START | A human's turn starts |
| Exploit Opening | Human Death Acolyte | TURN_START | A human's turn starts |
| Exploit Opening | Human Death Cultist | TURN_START | A human's turn starts |
| Exploit Opening | Human Guard | TURN_START | A human's turn starts |
| Exploit Opening | Human Knave | TURN_START | A human's turn starts |
| Exploit Opening | Human Raider | TURN_START | A human's turn starts |
| Exploit Opening | Human Rogue | TURN_START | A human's turn starts |
| Exploit Opening | Human Scoundrel | TURN_START | A human's turn starts |
| Exploit Opening | Human Scoundrel | TURN_START | A human's turn starts |
| Exploit Opening | Human Storm Mage | TURN_START | A human's turn starts |
| Exploit Opening | Human Trickshot | TURN_START | A human's turn starts |
| Laugh It Off | Iron Champion Doru | MAKES_STRIKE | An enemy makes a strike against Doru. |
| Liquid Hot Magma | [Lava](https://steelcompendium.io/compendium/main/Bestiary/Monsters/Monsters/Lava/Statblocks/Lava/) | ZONE_ENTER, ZONE_TURN_START | A creature or object enters the lava or starts their turn there, or starts their turn adjacent to the lava. |
| Courtesy Call | Orc Warleader | POWER_ROLL_RESULT | The target obtains a tier 1 outcome on one power roll. |
| Envious Imitation | Phantom Bredbeddle | TARGETED_BY_STRIKE | A creature targets the bredbeddle with a ranged strike. |
| Grasping Depths | [Quicksand](https://steelcompendium.io/compendium/main/Bestiary/Monsters/Monsters/Quicksand/Statblocks/Quicksand/) | ZONE_ENTER, ZONE_TURN_START | A creature or object enters the quicksand or starts their turn there. |
| Put It Out! | Shadow Elf Eclipse | USES_ABILITY | An enemy within distance uses an ability that emits light, including abilities that deal fire or lightning damage. |
| Devour Soul | Slaughter Demon | DIES | A creature within distance who has a soul dies. |
| Precog Reflexes | Time Raider Tyrannis | MAKES_STRIKE | A creature within distance makes a strike against the tyrannis. |
| You Didn't Pay Attention! | Trained Gummy Brick | MOVES, FORCE_MOVED | A creature moves or is force moved adjacent to the brick. |
| Acquired Taste | Troll Butcher | TAKES_DAMAGE | A creature within distance deals damage to the butcher with an ability that gains an edge, has a double edge, or uses a surge. |
| Thunderstruck | War Dog Taxiarch | TAKES_DAMAGE | An enemy within distance deals damage to the taxiarch. |
| Sneering Disregard | War Dog Tetrarch | POWER_ROLL | A creature within distance who is not taunted by the tetrarch targets the tetrarch with a power roll. |
| Do Not Hesitate in the Wode | Wode Elf Guerrilla | TURN_END | An ally ends their turn while the guerrilla hasn’t acted this round. |
| Wode Sickness | Wode Elf Warleader | TURN_END | An ally ends their turn. |
| 'Scuse Me, Boss | *class or origin* | TARGETED_BY_STRIKE | The warrior’s mentor is targeted by a strike while within  distance. |
| Exploit Opening | *class or origin* | TURN_START | A human's turn starts |
| Fulfill Your Destiny | *class or origin* | TURN_END | You or another hero ends their turn. |
| Keeper of Order | *class or origin* | POWER_ROLL | Once per round when you or an adjacent creature makes a power roll |
| Turnabout Is Fair Play | *class or origin* | POWER_ROLL | The target makes an ability roll that has an edge, a double  edge, a bane, or a double bane. |
| Word of Guidance | *class or origin* | POWER_ROLL | The target makes an ability roll for a damage-dealing ability. |
| Word of Judgment | *class or origin* | WOULD_TAKE_DAMAGE | The target would take damage from an ability that uses a power roll. |

### After seeing the outcome

A trigger whose effect says it is used after seeing the outcome or result of the roll does not lock the roll, whether it watches the roll or the creature being targeted. The roll is made and its result is held instead, so the owner decides with the result in front of them.

- A Spend in the trigger that halves the damage only halves it when the Spend is paid.
- When the trigger gives the strike a new target, the strike's damage and effects stay held until the new target is set, so nothing lands on the old target in the meantime.

### A bane on the strike that dealt the damage

A trigger that holds incoming damage and adds an edge or bane to the strike that dealt it re-tiers that target's result on the strike's chat message. The held damage is taken back, the result takes the new tier, and the damage is dealt again at that tier. A halving from another trigger on the same damage carries over. This needs Draw Steel: Combat Tools 1.2.7 or newer.

### Roll changes supplied on use

Another module can supply the roll change for one of its own triggered abilities at the moment it is used, such as a new base roll or an automatic tier outcome. The trigger holds the result like any roll modifying trigger, and its stack entry shows a **Changes the roll** chip. When it is used, the change lands on the chat message as a modifier for the targets it affects: a new base roll replaces the dice total, and an automatic tier outcome sets the tier while leaving the dice alone. Anything else that shifts the tier still applies on top. This needs Draw Steel: Combat Tools 1.2.5 or newer.

## Potency changing

Some triggers lower or raise the potency of the effects that come with the triggering damage, worded like "the potency of one effect associated with the damage is reduced by 1". Triggers reads that as **Change the Potency** and applies it as the held damage, or the held result of a strike, resolves.

- The change lands on the triggering chat message as a potency modifier for that target, so Combat Tools shows it on the effect and checks the new potency.
- A trigger that changes one effect asks its owner which one, when the chat message has more than one with a potency. A trigger that changes every effect needs no choice.
- A change by a characteristic, written as "your Reason score" or as the letter alone, such as "reduced by R", uses the owner's score.
- When the change is worded as part of spending the trigger's heroic resource, it only happens if the spend was paid.

The same goes for lines that change the potency of an ability as it is used, such as Blunted Will from the Censor's Judgement, Face the Storm and Null Field's Synaptic Break, and for lines that change the potency of effects aimed at a creature, such as Corven and Raden Growing Ferocity, Heat Drain and the Mummy Lord's Accursed Slam. The change lands on that ability's chat message for the creatures it affects. A line with no action applies on its own as the chat message is posted, and a triggered action applies when it is used from the stack.

This needs Draw Steel: Combat Tools 1.2.5 or newer.

## Changing the whole ability

Some triggers change every target of the ability that set them off, worded around "the triggering ability": all of its damage is halved, or all of its potencies are lowered. These watch the creature using the ability rather than a target.

- After the ability's power roll, its damage and effects are held on the stack like a post-roll trigger, until the trigger is used or declined.
- Using it adds the change to the ability's whole chat message: one halving for all of its damage, and a potency change for every target, including targets added later. Each target can still switch the change off.
- A potency change by a characteristic, including the letter form such as "reduced by R", uses the owner's score. One worded as part of a Spend only happens when the Spend is paid.

This needs **Post-Roll Resolution Holds** on and Draw Steel: Combat Tools 1.2.7 or newer. With the setting off, or when the ability has no power roll or no targets, the ability is not held: the trigger is offered on the stack like any other trigger, and a halving is made by hand.

## Damage of another type

A trigger that adds damage of a type the ability does not deal follows Combat Tools' **Extra Damage of Another Type** setting. With **Its Own Hit**, the bonus is its own damage row with that type's immunity and weakness. With **Converts the Damage**, the bonus joins the damage and turns all of it into that type. This needs Draw Steel: Combat Tools 1.2.7 or newer.

On Draw Steel 1.2, **Its Own Hit** doesn't add the bonus to the chat message yet. A notification names the target and the damage, to apply by hand.

## Halving the whole strike on a Spend

A trigger whose Spend halves the damage "for all targets of the triggering strike" halves the strike once, when the Spend is paid. The halving goes on the whole chat message, and targets that already took their damage are dealt it again at the halved amount. This needs Draw Steel: Combat Tools 1.2.7 or newer.

## Surges or extra damage for the triggering strike

A trigger on dealing damage whose effect gives surges to use on the triggering strike, or extra damage for it, takes that strike's damage back when it is used after the damage landed. That target's damage on the strike's chat message goes back to unapplied, so the surges or extra damage can be added with the damage modifier and the damage applied again. When the damage has not been applied yet, nothing is taken back and the change is added before it lands. This needs Draw Steel: Combat Tools 1.2.7 or newer.

## Redirects

Eighteen abilities move a strike from one target to another. Five modes:

| Mode | What happens |
|---|---|
| self | The trigger's owner becomes the target |
| reflect | The strike goes back at the striker |
| chooser | A creature is picked by hand |
| swap | Owner becomes the target and the two switch places |
| after | A chat message offers the retarget after the roll |

When a creature is picked by hand, the picker only offers creatures the trigger's text allows:

- "you or one ally" offers only the owner and their allies.
- "within distance of the triggering ability" measures from the creature that used it.
- "the new target must be within distance" uses the trigger's own distance, measured from its owner.
- "able to be targeted by the triggering strike" offers only creatures that strike could target.

## Forced movement

Forced movement made through Combat Tools is held before it starts, so a trigger can reduce it, add to it, or redirect it. See [Automation Tiers](Automation-Tiers).

- A trigger worded "the forced movement distance gains a bonus equal to or is reduced by" asks its owner, when used, whether to increase or reduce the distance.
- A trigger that raises or lowers the effective height of a fall asks the same way. A trigger on being force moved "or falls" also holds falls.
- When a trigger answers one of several forced movements from the same ability, the others wait until its movement has landed.
- Lines of Force asks whether to keep the original pull or slide or to push the new target instead. Its picker starts on the creature it answered: Enter keeps that creature, a click picks another. Picking yourself as the target of a push or pull ends the movement at 0 squares.
- With Draw Steel: Combat Tools 1.2.7 or newer, Combat Tools' forced movement and fall chat messages name the triggers that changed them.
