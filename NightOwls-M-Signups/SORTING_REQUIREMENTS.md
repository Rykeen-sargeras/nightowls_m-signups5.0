# NightOwls Mythic+ Sorting Rules

## Hard requirements

The sorter and manual **Save Groups** action reject any result that violates one of these rules:

- Exactly **1 Tank** per group.
- Exactly **1 Healer** per group.
- Exactly **3 DPS** per group.
- A player can appear only once.
- Admin-configured blocked players can never share a group.
- A player's role is derived from the class and specialization they selected. The sorter never changes it.

## Optimization order

Among legal results, the sorter optimizes in this order:

1. Form the maximum feasible number of complete five-player groups.
2. Place players who were available but benched in the previous archived M+ event.
3. Maximize group utility and interrupt coverage.
4. Prefer earlier signup order when otherwise tied.

A bench-priority player can be deferred only when role capacity, availability, or blocked-player constraints prevent placement. If that player is still benched when the event is archived, the shared archive batch keeps the priority active for the following week.

## DPS composition

- Preferred: **2 Melee + 1 Ranged** (`+25`).
- Secondary: **1 Melee + 2 Ranged** (`+20`).
- Three Ranged: `-15`.
- Three Melee: `-20`.

## Essential utility scoring

- First Bloodlust/Heroism: `+40`.
- First Battle Resurrection: `+40`.
- Third dependable interrupt: `+20`.
- Fourth dependable interrupt: an additional `+12`.

Groups with zero or only one dependable interrupt receive a penalty.

## Additional utility scoring

- Offensive magic dispel: `+12`.
- Enrage removal: `+12`.
- Poison removal: `+10`.
- Disease removal: `+8`.
- Curse removal: `+8`.
- Mass Dispel: `+15`.
- AoE stun: `+10`.
- Group defensive: `+8`.
- Group movement: `+6`.
- Relevant group buffs and debuffs: `+8` each when the group can use them.

## Conditional utility

Utility is calculated from the player's current specialization and confirmed signup settings.

- A Hunter counts as Bloodlust only when `can_provide_lust` is true.
- A Warlock counts as a dependable interrupt only when `can_interrupt` is true.
- Long-cooldown interrupts such as Shadow Priest Silence are not treated as primary dependable kicks.
- Healer interrupts are specialization-aware; Restoration Shaman counts, while healers without a normal interrupt do not.
- Talent-dependent utility is counted only through confirmed utility overrides.

## Blocked pairs

Admins can enter one blocked pair per line in the admin panel:

```text
PlayerA | PlayerB
PlayerC, PlayerD
```

The sorter will bench or rearrange players rather than put a blocked pair together.
