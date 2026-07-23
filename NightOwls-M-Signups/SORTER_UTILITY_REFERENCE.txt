1. Death Knight
Specializations
Spec	Role	Position
Blood	Tank	Melee
Frost	DPS	Melee
Unholy	DPS	Melee
Core group utility
Battle resurrection: Raise Ally
Interrupt: Mind Freeze, dependable short-cooldown melee interrupt
Enemy displacement: Death Grip
Group magic defensive: Anti-Magic Zone
AoE control: Blinding Sleet
Slow/kiting: Grip of the Dead
Extra Blood utility: Gorefiend’s Grasp for mass enemy grouping
No Bloodlust
No normal friendly dispel

Raise Ally is instant, Death Grip can reposition enemies or emergency-stop certain casts, and Anti-Magic Zone supplies party-wide magic mitigation.

Sorter tags
{
  class: "Death Knight",
  battleRez: true,
  bloodlust: false,
  interrupt: "short_melee",
  groupMagicDefensive: true,
  enemyGrip: true,
  massGrip: "blood_only",
  aoeStop: true,
  friendlyDispel: [],
  melee: true
}
Sorting value

A Death Knight should receive high priority when a group lacks:

Battle resurrection
Enemy displacement
A magic defensive
A dependable melee kick
2. Demon Hunter
Specializations
Spec	Role	Position
Vengeance	Tank	Melee
Havoc	DPS	Melee
Devourer	DPS	Mid-range/ranged hybrid

Devourer is officially considered a mid-range spellcaster, generally operating around 25 yards while optionally using melee abilities.

Core group utility
Group debuff: Chaos Brand, increases magic damage enemies receive
Interrupt: Disrupt
Offensive magic dispel: Consume Magic
Single-target hard CC: Imprison
AoE stun: Chaos Nova; Devourer has Void Nova
AoE fear/disorient: Sigil of Misery
Group defensive: Darkness, depending on talent availability
Vengeance: Additional sigil-based control, including silence options
Devourer: Can gain extended-range utility and additional cleanse options
No Bloodlust
No battle resurrection

Chaos Brand currently supplies a 3% magic-damage-taken increase, making Demon Hunter particularly valuable in magic-heavy compositions.

Sorter tags
{
  class: "Demon Hunter",
  battleRez: false,
  bloodlust: false,
  interrupt: "short",
  offensiveMagicDispel: true,
  magicDamageBuff: true,
  aoeStop: true,
  hardCC: true,
  groupDefensive: "talent_dependent",
  positionBySpec: {
    Vengeance: "melee",
    Havoc: "melee",
    Devourer: "mid_range"
  }
}
Sorting value

Prioritize Demon Hunter when:

The group has multiple magic-damage classes
The group needs an offensive purge
The group needs additional AoE stops
The group needs a reliable interrupt
3. Druid
Specializations
Spec	Role	Position
Guardian	Tank	Melee
Feral	DPS	Melee
Balance	DPS	Ranged
Restoration	Healer	Ranged
Core group utility
Battle resurrection: Rebirth
Group buff: Mark of the Wild, currently 3% Versatility
Enrage removal: Soothe
Friendly cleanse: Remove Corruption removes poison and curse
Restoration cleanse: Adds friendly magic dispel
Feral/Guardian interrupt: Skull Bash, short melee interrupt
Balance interrupt: Solar Beam, long-cooldown AoE silence
Restoration: No standard interrupt in Midnight
Movement: Stampeding Roar
Knockback: Typhoon
Grouping/control: Ursol’s Vortex
Roots: Entangling Roots or Mass Entanglement
Stuns/disorients: Mighty Bash, Incapacitating Roar
No Bloodlust

Druids provide unusually wide role compression through Rebirth, Mark of the Wild, Soothe, poison/curse removal and strong crowd control.

Sorter tags
{
  class: "Druid",
  battleRez: true,
  bloodlust: false,
  groupVersatilityBuff: true,
  soothe: true,
  friendlyDispel: ["poison", "curse"],
  healerDispel: ["magic", "poison", "curse"],
  interruptBySpec: {
    Guardian: "short_melee",
    Feral: "short_melee",
    Balance: "long_aoe_silence",
    Restoration: "none"
  },
  knockback: true,
  aoeControl: true,
  groupMovement: true
}
Sorting value

A Druid is one of the strongest utility fillers when a group lacks:

Battle resurrection
Enrage removal
Poison or curse removal
Group movement
Versatility buff
4. Evoker
Specializations
Spec	Role	Position
Devastation	DPS	Ranged, approximately 25 yards
Augmentation	Support DPS	Ranged, approximately 25 yards
Preservation	Healer	Ranged, approximately 30 yards
Core group utility
Bloodlust: Fury of the Aspects
Interrupt: Quell for Devastation and Augmentation
Preservation: No normal interrupt in Midnight
Group buff: Blessing of the Bronze
Poison removal: Expunge
Broad cleanse: Cauterizing Flame can remove multiple effect categories, including bleeds
Preservation dispel: Adds normal friendly magic dispel coverage
Group defensive: Zephyr
Ally repositioning: Rescue
Movement cooldown support: Time Spiral
Knockback: Wing Buffet
Knock-up: Tail Swipe
Hard CC: Sleep Walk
CC amplifier: Oppressing Roar
No battle resurrection

Evokers combine Bloodlust with poison removal, broad cleanse options, multiple stops and strong group-support tools.

Sorter tags
{
  class: "Evoker",
  battleRez: false,
  bloodlust: true,
  interruptBySpec: {
    Devastation: "medium_ranged",
    Augmentation: "medium_ranged",
    Preservation: "none"
  },
  friendlyDispel: ["poison"],
  broadCleanse: "talent_dependent",
  healerMagicDispel: true,
  groupDefensive: true,
  allyReposition: true,
  knockback: true,
  knockup: true,
  hardCC: true,
  midRange: true
}
Sorting value

Evoker is especially valuable when the group needs:

Bloodlust
Ranged DPS
Poison removal
Extra group defensives
Knockbacks or stops
5. Hunter
Specializations
Spec	Role	Position
Beast Mastery	DPS	Ranged
Marksmanship	DPS	Ranged
Survival	DPS	Melee
Core group utility
Bloodlust: Primal Rage through a Ferocity pet
Mark Bloodlust as pet-dependent
BM/MM interrupt: Counter Shot, ranged interrupt
Survival interrupt: Muzzle, shorter melee interrupt
Magic/enrage removal: Tranquilizing Shot
Hard CC: Freezing Trap
Stun: Intimidation
Root/control: Binding Shot
Slow: Tar Trap
Threat transfer: Misdirection
Mechanic removal: Feign Death can cancel certain targeted effects
External defensive: Roar of Sacrifice when available through pet/talent choices
No battle resurrection

Hunter is one of the few classes that can provide both Bloodlust and an offensive magic/enrage dispel, but the sorter must confirm that an appropriate pet is available.

Sorter tags
{
  class: "Hunter",
  battleRez: false,
  bloodlust: "requires_ferocity_pet",
  interruptBySpec: {
    BeastMastery: "medium_ranged",
    Marksmanship: "medium_ranged",
    Survival: "short_melee"
  },
  offensiveMagicDispel: true,
  soothe: true,
  hardCC: true,
  stun: true,
  root: true,
  threatTransfer: true,
  externalDefensive: "pet_or_talent_dependent"
}
Important AI rule

Do not count Hunter as guaranteed Bloodlust unless:

player.canProvideLust === true

A Marksmanship Hunter may prefer playing without an active pet and would need to summon one to provide Primal Rage.

6. Mage
Specializations
Spec	Role	Position
Arcane	DPS	Ranged
Fire	DPS	Ranged
Frost	DPS	Ranged
Core group utility
Bloodlust: Time Warp
Interrupt: Counterspell, ranged interrupt
Group buff: Arcane Intellect
Curse removal: Remove Curse
Offensive magic dispel/steal: Spellsteal
Hard CC: Polymorph
Roots: Frost Nova and related effects
AoE control: Spec and talent dependent
Group shielding: Mass Barrier when available
Personal immunities: Ice Block and related variants
No battle resurrection

Mage provides Bloodlust, a ranged interrupt, curse removal, Spellsteal and strong hard crowd control.

Sorter tags
{
  class: "Mage",
  battleRez: false,
  bloodlust: true,
  interrupt: "medium_ranged",
  groupIntellectBuff: true,
  friendlyDispel: ["curse"],
  offensiveMagicDispel: true,
  spellSteal: true,
  hardCC: true,
  roots: true,
  groupShield: "talent_dependent",
  ranged: true
}
Sorting value

Mage should score particularly well when:

The group lacks Bloodlust
The group has multiple Intellect users
Curse removal is missing
A ranged interrupt is needed
The dungeon rewards Spellsteal
7. Monk
Specializations
Spec	Role	Position
Brewmaster	Tank	Melee
Windwalker	DPS	Melee
Mistweaver	Healer	Mostly melee-oriented healer
Core group utility
Group debuff: Mystic Touch, increases physical damage taken
Brewmaster/Windwalker interrupt: Spear Hand Strike, short melee interrupt
Mistweaver: No interrupt in Midnight
Brewmaster/Windwalker Detox: Poison and disease removal
Mistweaver Detox: Magic, poison and disease removal
AoE stun: Leg Sweep
Enemy displacement: Ring of Peace
Single-target hard CC: Paralysis
Movement/root removal: Tiger’s Lust
Extra tank control: Brewmaster has strong displacement and kiting tools
No Bloodlust
No battle resurrection

Mystic Touch currently increases physical damage taken by 5%, making Monk valuable in melee and physical-heavy groups.

Sorter tags
{
  class: "Monk",
  battleRez: false,
  bloodlust: false,
  physicalDamageBuff: true,
  interruptBySpec: {
    Brewmaster: "short_melee",
    Windwalker: "short_melee",
    Mistweaver: "none"
  },
  friendlyDispelBySpec: {
    Brewmaster: ["poison", "disease"],
    Windwalker: ["poison", "disease"],
    Mistweaver: ["magic", "poison", "disease"]
  },
  aoeStun: true,
  displacement: true,
  hardCC: true,
  freedomEffect: true
}
Sorting value

Monk is especially good when:

The group has two melee or other physical attackers
Poison/disease removal is missing
The group needs an AoE stun
The tank needs displacement or kiting support
8. Paladin
Specializations
Spec	Role	Position
Protection	Tank	Melee
Holy	Healer	Usually melee
Retribution	DPS	Melee
Core group utility
Battle resurrection: Intercession
Protection/Retribution interrupt: Rebuke, short melee interrupt
Holy: No normal interrupt in Midnight
Protection: Avenger’s Shield gives additional ranged caster control
Cleanse Toxins: Poison and disease removal
Holy Cleanse: Magic removal, with expanded poison/disease coverage
Group aura: Devotion Aura, passive group damage reduction
Freedom: Blessing of Freedom
Physical immunity: Blessing of Protection
External defensive: Blessing of Sacrifice
Emergency healing: Lay on Hands and Word of Glory
Single-target stun: Hammer of Justice
AoE disorient: Blinding Light
No Bloodlust

Paladin provides battle resurrection, strong external blessings, cleanses, passive group mitigation and significant off-healing.

Sorter tags
{
  class: "Paladin",
  battleRez: true,
  bloodlust: false,
  interruptBySpec: {
    Protection: "short_melee_plus_ranged_control",
    Retribution: "short_melee",
    Holy: "none"
  },
  friendlyDispel: ["poison", "disease"],
  healerDispel: ["magic", "poison", "disease"],
  passiveGroupDefensive: true,
  externalDefensive: true,
  freedom: true,
  physicalImmunityExternal: true,
  offHealing: true,
  stun: true,
  aoeStop: true
}
Sorting value

Paladin is extremely valuable when the group needs:

Battle resurrection
Defensive externals
Poison/disease removal
Passive group mitigation
Emergency off-healing
9. Priest
Specializations
Spec	Role	Position
Discipline	Healer	Ranged
Holy	Healer	Ranged
Shadow	DPS	Ranged
Core group utility
Group buff: Power Word: Fortitude, currently increases Stamina
External damage support: Power Infusion
Shadow interrupt: Silence, long-cooldown ranged interrupt
Discipline/Holy: No interrupt in Midnight
Friendly magic dispel: Purify for healing specs
Disease removal: Purify Disease
Offensive magic dispel: Dispel Magic
Mass dispel: Mass Dispel
Route utility: Mind Soothe
AoE fear: Psychic Scream
Undead CC: Shackle Undead
Defensive support: Pain Suppression, Guardian Spirit or Power Word: Barrier, depending on specialization
No Bloodlust
No battle resurrection

Shadow’s Silence is currently a 30-second interrupt, while all Priest specs retain Fortitude, Mass Dispel and Mind Soothe utility.

Sorter tags
{
  class: "Priest",
  battleRez: false,
  bloodlust: false,
  groupStaminaBuff: true,
  powerInfusion: true,
  interruptBySpec: {
    Shadow: "long_ranged",
    Discipline: "none",
    Holy: "none"
  },
  offensiveMagicDispel: true,
  massDispel: true,
  diseaseDispel: true,
  healerMagicDispel: true,
  routeUtility: true,
  aoeFear: true,
  externalDefensive: "healer_specs"
}
Sorting value

Priest is strong when:

The group lacks Stamina
Mass Dispel has high dungeon value
The route can benefit from Mind Soothe
The group needs a strong external defensive

Do not treat Shadow Priest as a primary reliable kick provider. Silence has substantially less availability than a 12–15 second melee interrupt.

10. Rogue
Specializations
Spec	Role	Position
Assassination	DPS	Melee
Outlaw	DPS	Melee
Subtlety	DPS	Melee
Core group utility
Interrupt: Kick, dependable short melee interrupt
Enrage removal: Shiv
Group stealth: Shroud of Concealment
Pre-combat CC: Sap
Single-target CC: Blind
Stun: Kidney Shot and Cheap Shot
Slow: Crippling Poison
Cast/attack reduction: Numbing Poison
Group damage reduction utility: Atrophic Poison
Threat redirection: Tricks of the Trade
No Bloodlust
No battle resurrection
No normal friendly dispel

Shiv removes enrage effects, while Rogue also supplies Shroud, poisons and extensive single-target control.

Sorter tags
{
  class: "Rogue",
  battleRez: false,
  bloodlust: false,
  interrupt: "short_melee",
  soothe: true,
  groupStealth: true,
  hardCC: true,
  stun: true,
  slow: true,
  utilityPoison: true,
  threatTransfer: true,
  melee: true
}
Sorting value

Rogue should score highly for:

Interrupt coverage
Enrage removal
Planned skips
Single-target mob control
Supporting a tank through poisons and Tricks
11. Shaman
Specializations
Spec	Role	Position
Elemental	DPS	Ranged
Enhancement	DPS	Melee
Restoration	Healer	Ranged
Core group utility
Bloodlust/Heroism
Interrupt: Wind Shear, short-cooldown ranged interrupt
Restoration Shaman is the only Midnight healer with a normal interrupt
Group buff: Skyfury
Offensive magic dispel: Purge
Curse removal: Cleanse Spirit
Restoration dispel: Magic and curse removal
AoE poison removal: Poison Cleansing Totem
Fear removal: Tremor Totem
AoE stun: Capacitor Totem
Hard CC: Hex
Movement: Wind Rush Totem
Roots/slows: Earthgrab and Earthbind Totem
Off-healing: Strong for DPS specializations
No battle resurrection

Shaman combines Bloodlust, Purge, poison cleansing, a ranged short-cooldown kick and broad totem utility.

Sorter tags
{
  class: "Shaman",
  battleRez: false,
  bloodlust: true,
  interrupt: "short_ranged",
  healerHasInterrupt: true,
  offensiveMagicDispel: true,
  friendlyDispel: ["curse"],
  healerDispel: ["magic", "curse"],
  aoePoisonDispel: true,
  fearRemoval: true,
  aoeStun: true,
  hardCC: true,
  groupMovement: true,
  groupBuff: true,
  offHealing: true
}
Sorting value

Shaman receives exceptionally high utility value because one player can cover:

Bloodlust
A ranged short kick
Offensive Purge
Poison removal
Curse removal
Fear removal
AoE stun

Restoration Shaman should get an extra interrupt score that no other healer receives.

12. Warlock
Specializations
Spec	Role	Position
Affliction	DPS	Ranged
Demonology	DPS	Ranged
Destruction	DPS	Ranged
Core group utility
Battle resurrection: Soulstone
Interrupt: Usually pet-dependent through Felhunter Spell Lock
Demonology: Can have additional demon-based stops or interrupts
Friendly magic dispel: Imp-based Singe Magic, pet-dependent
Offensive magic dispel: Felhunter-based Devour Magic, pet-dependent
Healthstones: Create Soulwell
Movement/skip utility: Demonic Gateway
AoE stun: Shadowfury
Fear: Fear
Short horror/control: Mortal Coil
Specialized CC: Banish
Caster weakening: Curse of Tongues
Physical weakening: Curse of Weakness
Summoning: Ritual of Summoning
No Bloodlust

Warlock consistently brings Soulstone, Healthstones, Shadowfury, Gateway and curses, but its interrupt and dispel profile can depend on its active demon and talents.

Sorter tags
{
  class: "Warlock",
  battleRez: true,
  bloodlust: false,
  interrupt: "pet_dependent",
  friendlyMagicDispel: "pet_dependent",
  offensiveMagicDispel: "pet_dependent",
  healthstones: true,
  gateway: true,
  aoeStun: true,
  fear: true,
  hardCC: true,
  casterDebuff: true,
  ranged: true
}
Important AI rule

Do not automatically count a Warlock as a dependable kick unless the signup confirms:

player.canInterrupt = true;

A Warlock may be using a demon or build that does not provide the normal Felhunter interrupt.

13. Warrior
Specializations
Spec	Role	Position
Protection	Tank	Melee
Arms	DPS	Melee
Fury	DPS	Melee
Core group utility
Interrupt: Pummel, dependable short melee interrupt
Group buff: Battle Shout, benefits physical-focused groups
Group defensive: Rallying Cry
AoE stun: Shockwave
Single-target stun: Storm Bolt
AoE fear: Intimidating Shout
Slow: Piercing Howl
Spell interaction: Spell Reflection
Protection: Additional AoE interrupt/control through Disrupting Shout
No Bloodlust
No battle resurrection
No friendly dispel
No offensive purge

Warrior utility is concentrated around Battle Shout, Rallying Cry, stuns and interrupts rather than dispels.

Sorter tags
{
  class: "Warrior",
  battleRez: false,
  bloodlust: false,
  interrupt: "short_melee",
  physicalGroupBuff: true,
  groupDefensive: true,
  aoeStun: true,
  singleTargetStun: true,
  aoeFear: true,
  slow: true,
  spellReflect: true,
  aoeInterrupt: "protection_only",
  melee: true
}
Sorting value

Warrior becomes more valuable when:

The group contains multiple melee/physical attackers
The group needs Rallying Cry
AoE stops are missing
A dependable short kick is needed
Recommended utility categories for your code

Instead of giving each class one general score, store individual capabilities:

{
  essential: {
    bloodlust: false,
    battleRez: false,
    reliableInterrupt: false
  },

  positioning: {
    melee: false,
    ranged: false,
    midRange: false
  },

  interrupts: {
    shortMelee: 0,
    shortRanged: 0,
    mediumRanged: 0,
    longRanged: 0,
    aoeInterrupts: 0,
    conditionalInterrupts: 0
  },

  dispels: {
    friendlyMagic: false,
    poison: false,
    disease: false,
    curse: false,
    bleed: false,
    offensiveMagic: false,
    enrage: false,
    massDispel: false
  },

  control: {
    stuns: 0,
    aoeStuns: 0,
    hardCC: 0,
    knockbacks: 0,
    grips: 0,
    roots: 0,
    fears: 0
  },

  support: {
    groupDefensive: false,
    externalDefensive: false,
    offHealing: false,
    groupMovement: false,
    routeSkip: false,
    healthstones: false
  },

  groupBuffs: {
    stamina: false,
    intellect: false,
    physicalDamage: false,
    magicDamage: false,
    versatility: false,
    mastery: false,
    damageReductionAura: false
  }
}
Best way to score the classes

For your preferred two melee and one ranged DPS setup:

Essential:
+40 first Bloodlust
+40 first battle resurrection
+20 third dependable interrupt
+12 fourth dependable interrupt

Position:
+25 for 2 melee + 1 ranged
+20 for 1 melee + 2 ranged
-15 for 3 ranged
-20 for 3 melee

Important utility:
+12 offensive magic dispel
+12 enrage removal
+10 poison removal
+8 disease removal
+8 curse removal
+15 Mass Dispel
+10 AoE stun
+8 group defensive
+6 group movement

Group synergy:
+8 Battle Shout with physical-heavy group
+8 Arcane Intellect with caster-heavy group
+8 Mystic Touch with physical-heavy group
+8 Chaos Brand with magic-heavy group
+8 Mark of the Wild
+8 Power Word: Fortitude

The AI should calculate utility from the player’s current specialization, selected talents and pet choice, rather than assuming every possible class ability is available.