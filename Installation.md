# Installation

## Requirements

**socketlib** 1.1.3 or newer, which coordinates decisions across clients. The module cannot work without it.

**Draw Steel: Target Damage**, which supplies the damage rows the module locks and updates when a post-roll trigger is held.

**Draw Steel: CTLib** 1.3.0 or newer, the shared library of the Combat Tools family, which supplies the token pickers and the check for who a trigger can be redirected to.

Foundry will not let the module enable without all three, and offers to install them with it.

## Recommended

**Draw Steel: Combat Tools** 1.2.5 or newer is relied upon to actually perform forced movement, so it unlocks the forced movement tier of events. It also shows the roll changes and potency changes triggers make on the card.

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
