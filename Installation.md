# Installation

## Requirements

**socketlib** 1.1.3 or newer, which coordinates decisions across clients. The module cannot work without it.

**Draw Steel: CTLib** 2.0.0 or newer, the shared library of the Combat Tools family, which supplies the token pickers, the check for who a trigger can be redirected to, the tooltips and the settings layout.

Foundry will not let the module enable without both, and offers to install them with it.

The module runs on Draw Steel 1.1 and Draw Steel 1.2.

## Recommended

**Draw Steel: Target Damage**, on Draw Steel 1.1 only. Damage applied through it sets off damage triggers and roll changes, and it supplies the damage rows the module locks and updates when a post-roll trigger is held. On Draw Steel 1.2, the system puts a section for each target in the chat message and the module reads those instead, so leave Target Damage off there.

**Draw Steel: Combat Tools** 1.2.5 or newer is relied upon to actually perform forced movement and falls, so it unlocks the forced movement and fall tiers of events. It also shows the roll changes and potency changes triggers make on the chat message. Version 1.2.7 or newer is needed for triggers that change a whole ability, re-tier a held row, halve a whole strike on a Spend or add damage of another type, and for its forced movement and fall chat messages to name the triggers that changed them.

On Draw Steel 1.2, every change a trigger makes to an ability's chat message goes through Combat Tools 2.2.0 or newer: roll changes, potency changes, damage bonuses, halving the strike, re-tiering, take back and squad damage. Without Combat Tools there, those changes don't reach the chat message and are made by hand. Held damage still lands, at the amount the triggers left it.

**libWrapper** 1.12.0 or newer is what lets the module catch damage before it lands. Without it, triggers that reduce or prevent damage cannot hold it, and drop to prompting once the damage has already been applied.

## First load

Nothing to set up. Every triggered ability already on a sheet is read as soon as the world loads, and new ones are read as they arrive.

The first Director to load claims the **Primary Director** seat automatically. If your table has more than one Director, check that the right person holds it, in Draw Steel: CTLib's settings.

## Checking it works

Open any creature with a triggered ability. Its sheet shows a badge reporting how far the module understands it. Hover for the detail. If it says **Fully automated**, the trigger is being watched.

If it says **Unrecognized trigger**, the parser could not read that sentence. That is what the manual override is for; see [Not Yet Automated](Not-Yet-Automated#manual-override).

## Related Pages

- [How Triggers Work](How-Triggers-Work)
- [Automation Tiers](Automation-Tiers)
- [Settings Reference](Settings-Reference)
