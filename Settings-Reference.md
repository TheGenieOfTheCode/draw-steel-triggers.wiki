# Settings Reference

Every setting Draw Steel: Triggers adds, in the order the settings window shows them. World settings apply to everyone and only the Director can change them; client settings are per person.

The settings tab uses the same layout as the other Draw Steel modules. The book icon on a heading, and on some settings, opens the matching wiki page. A setting that needs another module shows that module's badge and is greyed out while it is not active: **Forced Movement Interrupts** needs Draw Steel: Combat Tools, and **Resources UI Sync** needs Draw Steel - Resources UI. A setting marked "only with" is greyed out while the setting above it is off.

This page is generated from the module's code, so it always matches the version it was built from.

## General

| Setting | Default | Scope | What it does |
|---|---|---|---|
| **Only Trigger During Active Combat** | On | World | Triggers are only checked if there is an active combat on the activated scene. |
| &nbsp;&nbsp;↳ All Scene Tokens Can Trigger | Off | World | Every token on the scene can trigger its triggers regardless of if it's in combat or not. |
| **Require Line of Effect** | On | World | A trigger that reaches another creature also needs line of effect to it, as targeting does. Turn off to check distance only. |
| **Track Triggered Actions** | On | World | Track when a combatant spends their triggered action and stop reminding them about non-free triggers until the next round. |
| **Chat Reminders** | On | World | Whisper a reminder to an ability's owner when its trigger condition may have occurred. |

## The Trigger Stack

| Setting | Default | Scope | What it does |
|---|---|---|---|
| **Damage Prompts** | On | World | When a creature takes damage, dies, or becomes winded, matching triggered abilities appear in the Trigger Stack with Use and Decline instead of a chat reminder. |
| **Condition Prompts** | On | World | When a creature gains a condition, an effect on it ends, or a grab is broken, matching triggered abilities appear in the Trigger Stack with Use and Decline instead of a chat reminder. |
| **Stack Decision Timer** | Off | World | Triggers on the stack auto-decline after the Roll Lock Grace Period elapses with no decision. Choosing Use grants the rest of the group fresh time. |
| **Skip Empty Ability Dialogs** | On | World | Using a trigger from the stack skips the ability's dialog when it has no power roll, no resource to spend and no damage type to pick. |
| **Skip the Held Damage Window** | On | World | When the stack's triggers already change held damage, such as halving it, apply the result straight away instead of opening the damage window. |
| **Automatically Use Mandatory Costless Triggers** | On | World | Triggers that always happen and cost nothing, such as damage bonuses and changes to forced movement or falls, apply on their own. When off, they wait on the Trigger Stack like any other. |
| &nbsp;&nbsp;↳ Automatically Use All Costless Triggers (only with Automatically Use Mandatory Costless Triggers on) | Off | World | Also uses optional triggers that cost nothing the moment they reach the stack. Needs the setting above. Triggered actions and once per round triggers still wait. |
| **Trigger Badges on Tokens** | On | Client | When a token gets a trigger, a badge shows over it, with a count when more than one is waiting. Click it to open the Trigger Stack at that trigger. |
| &nbsp;&nbsp;↳ Fade Trigger Badges (only with Trigger Badges on Tokens on) | Off | Client | Badges fade a few seconds after they appear. With this off, a badge stays on the token until its triggers are decided, counting down as they are. |
| &nbsp;&nbsp;↳ Badges Instead of Opening the Stack (only with Trigger Badges on Tokens on) | On | Client | Let the badge tell you about a new trigger instead of opening the Trigger Stack. Turn this off to have the stack open itself too. |
| Pan to New Triggers | Off | Client | When a trigger you can decide appears off screen, the map pans to its creature. Triggers that appear together get one pan to the middle of them. |

## Rolls and Strikes

| Setting | Default | Scope | What it does |
|---|---|---|---|
| **Roll Lock** | On | World | Hold ability rolls while triggered abilities that could interrupt them wait for a Use or Decline decision. Only applies during combat. |
| **Roll Lock Grace Period** | 15 | World | After Use is chosen, a held roll, held damage or held results go ahead once the triggered ability posts, or after this many seconds if it never does. |
| **Post-Roll Resolution Holds** | On | World | When a creature has a trigger that answers a strike's roll, such as a retroactive bane, the strike's damage and effects wait on the stack until the trigger is decided. |
| **Hold Every Post-Roll Trigger** | Off | World | Also hold the strike for triggers that do not change it, such as Ram's Defiance, so a creature can act before a killing blow lands. Off, those are offered without holding the strike. Triggers that change the strike always hold. |
| **Free Strike Messages** | On | World | A monster's Free Strike posts its damage to chat as that monster, so it's applied from the chat message and triggers know who struck. |

## Damage and Forced Movement

| Setting | Default | Scope | What it does |
|---|---|---|---|
| **Damage Interrupts** | On | World | Hold incoming damage before it lands when the target or an ally has a triggered ability that modifies it, such as halving. The Director confirms the final amount after triggers resolve. Only applies during combat. |
| **Forced Movement Interrupts** | On | World | Hold forced movement before it starts while a trigger that can reduce, boost or redirect it, such as Lines of Force or Repel, waits for a decision. |

## Turns

| Setting | Default | Scope | What it does |
|---|---|---|---|
| **Turn Interrupts** | On | World | Hold a creature's activation while triggered abilities that can take the turn instead, such as Prescient Grace, Hesitation is Weakness, Fulfill Your Destiny or Time Loop, wait for a Use or Decline decision. Only applies during combat. |
| **Offer Villain Actions** | On | World | When a hero's turn ends, offer the Director the villain actions each standing villain has not used yet, and hold the turn until they choose. Each one is offered once per combat, and a villain that has used one waits for the next round. |

## Feature Triggers

| Setting | Default | Scope | What it does |
|---|---|---|---|
| **Feature Triggers** | On | World | Triggers written into hero features, ancestry traits, titles, perks, complications and treasures. A coin before each line opens it in the trigger builder. |
| **Derived Trigger Abilities** | On | World | Each trigger found in a feature becomes its own triggered ability on the actor, listed with the others. Edit one to correct it; delete one to ignore that trigger. |
| &nbsp;&nbsp;↳ Link Derived Triggers in Chat (only with Derived Trigger Abilities on) | On | World | An ability's chat message shows each trigger that became its own ability as a link to it, instead of the trigger's full text. Abilities only. |
| **Spend Consumables Automatically** | Off | World | Using a trigger from a consumable takes one from its stack straight away, instead of asking with a button. A consumable with none left stops triggering either way. |
| **Feature Messages on Share** | On | World | Share on a feature, perk, ancestry trait or complication posts a message shaped like an ability, with buttons for its gains, damage, conditions and rolls. |
| **Track by Hand Message** | On | World | When a combat starts, each player gets a whispered chat message listing what Triggers doesn't automate for their heroes. The Director gets the rest. See [Not Yet Automated](Not-Yet-Automated#the-track-by-hand-message). |
| **Add Basic Malice Features** | On | World | Monsters that join a combat get Brutal Effectiveness and Malicious Strike on their sheet, the two Malice features every monster can use. |
| **Ignored Features** | None | World | Features that never get feature triggers. Click a feature to stop ignoring it. The Ignore button in a feature's trigger builder adds to this list too. |

## Heroic Resources

| Setting | Default | Scope | What it does |
|---|---|---|---|
| **Heroic Resource Gains** | Gain Automatically | World | Heroic resource gains written in each hero's features, such as a Fury taking damage. Gain them automatically, or offer each one on the Trigger Stack for the player to use or decline. |
| **Resources UI Sync** | On | World | Mark each gain as used in Draw Steel - Resources UI, and let its undo button take a gain back. Works while Resources UI's combat tracking is on. |
| **Resource Gains in the Trigger List** | On | Client | List each hero's heroic resource gains in the Trigger Stack's trigger list, so you can snooze them like any other trigger. |

## Debug

| Setting | Default | Scope | What it does |
|---|---|---|---|
| **Debug Mode** | Off | World | Log trigger detection details to the console. |
