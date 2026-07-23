# Smart Sort V10 Changes

- Replaced the original greedy sorter with a two-stage constraint-safe optimizer that stays responsive on larger rosters.
- Enforced a final safety gate before any automatic or manually edited group is saved.
- Enforced exactly **1 Tank, 1 Healer and 3 DPS** in every group.
- Prevented duplicate players, including case-insensitive duplicate names.
- Added admin-managed blocked player pairs; blocked players can never share a group.
- Locked every player to the role derived from the class and specialization selected at signup.
- Made the **Lock & Sort** action atomic: the roster is locked only after a valid sort succeeds.
- Made the Friday scheduled sorter use the same blocked pairs, bench priority and player-specific utility as the admin button.
- Fixed scheduled archives so each weekly event uses one shared batch ID and preserves signup status and utility confirmations.
- Prioritized available players benched in the previous archived M+ event ahead of utility and signup order.
- If a priority player is benched again, the next archive keeps that priority active for the following week.
- Added requested utility scoring for Bloodlust, Battle Resurrection, dependable interrupts, melee/ranged composition, dispels, control, defensives, movement and separate class buffs/debuffs.
- Preferred **2 Melee / 1 Ranged**, then **1 Melee / 2 Ranged**.
- Counted Hunter Bloodlust only when the player confirms a Ferocity pet.
- Counted Warlock interrupt coverage only when the player confirms the appropriate demon/build.
- Added admin blocked-pair entry and group badges for Lust, B-Rez, dependable kicks and melee/ranged composition.
- Added 17 automated tests, a 20-roster randomized validation run, and a 43-player stress test that formed all six possible legal groups.

Database columns and the sorting settings table are added automatically at application startup. No manual migration command is required.
