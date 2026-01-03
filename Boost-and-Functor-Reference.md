# Boost and Functor Reference
This page tries to provide more descriptive detail of various functors and boosts outlined in LSLibDefinitions.


## Enumerations
<details>
<summary>(Click to Expand)</summary>

- ### AdvantageContext
	- AttackRoll
	- AttackTarget
	- SavingThrow
	- AllSavingThrows
	- Ability
	- AllAbilities
	- Skill
	- AllSkills
	- SourceDialogue
	- DeathSavingThrow
	- Concentration

- ### AllEnum
	- All

- ### AttackRollAbility
	- SpellCastingAbility
	- UnarmedMeleeAbility
	- AttackAbility

- ### AttackType
	- DirectHit
	- MeleeWeaponAttack
	- RangedWeaponAttack
	- MeleeOffHandWeaponAttack
	- RangedOffHandWeaponAttack
	- MeleeSpellAttack
	- RangedSpellAttack
	- MeleeUnarmedAttack
	- RangedUnarmedAttack

- ### CriticalHitResult
	- Success
	- Failure

- ### CriticalHitType
	- AttackTarget
	- AttackRoll

- ### CriticalHitWhen
	- Never
	- Always
	- ForcedAlways

- ### DamageReductionType
	- Half
	- Flat
	- Threshold

- ### DealDamageWeaponDamageType
	- MainWeaponDamageType
	- OffhandWeaponDamageType
	- MainMeleeWeaponDamageType
	- OffhandMeleeWeaponDamageType
	- MainRangedWeaponDamageType
	- OffhandRangedWeaponDamageType
	- SourceWeaponDamageType
	- ThrownWeaponDamageType

- ### EngineStatusType
	- DYING
	- HEAL
	- KNOCKED_DOWN
	- TELEPORT_FALLING
	- BOOST
	- REACTION
	- STORY_FROZEN
	- SNEAKING
	- UNLOCK
	- FEAR
	- SMELLY
	- INVISIBLE
	- ROTATE
	- MATERIAL
	- CLIMBING
	- INCAPACITATED
	- INSURFACE
	- POLYMORPHED
	- EFFECT
	- DEACTIVATED
	- DOWNED

- ### ExecuteWeaponFunctorsType
	- MainHand
	- OffHand
	- BothHands

- ### ForceFunctorAggression
	- Aggressive
	- Friendly
	- Neutral

- ### ForceFunctorOrigin
	- OriginToEntity
	- OriginToTarget
	- TargetToEntity

- ### HealingDirection
	- Incoming
	- Outgoing

- ### Magical
	- Magical
	- Nonmagical

- ### MovementSpeedType
	- Stroll
	- Walk
	- Run
	- Sprint

- ### Nonlethal
	- Lethal
	- Nonlethal

- ### ProficiencyBonusBoostType
	- AttackRoll
	- AttackTarget
	- SavingThrow
	- AllSavingThrows
	- Ability
	- AllAbilities
	- Skill
	- AllSkills
	- SourceDialogue
	- WeaponActionDC

- ### ResistanceBoostFlags
	- None
	- Resistant
	- Immune
	- Vulnerable
	- BelowDamageThreshold
	- ResistantToMagical
	- ImmuneToMagical
	- VulnerableToMagical
	- ResistantToNonMagical
	- ImmuneToNonMagical
	- VulnerableToNonMagical

- ### ResourceReplenishType
	- Never
	- Default
	- Combat
	- Rest
	- ShortRest
	- FullRest
	- ExhaustedRest

- ### Result
	- Success
	- Failure

- ### ResurrectType
	- Living
	- Guaranteed
	- Construct
	- Undead

- ### RollAdjustmentType
	- All
	- Distribute

- ### SetStatusDurationType
	- SetMinimum
	- ForceSet
	- Add
	- Multiply

- ### SkillType
	- Deception
	- Intimidation
	- Performance
	- Persuasion
	- Acrobatics
	- SleightOfHand
	- Stealth
	- Arcana
	- History
	- Investigation
	- Nature
	- Religion
	- Athletics
	- AnimalHandling
	- Insight
	- Medicine
	- Perception
	- Survival

- ### SpellCooldownType
	- Default
	- OncePerTurn
	- OncePerCombat
	- UntilRest
	- OncePerTurnNoRealtime
	- UntilShortRest
	- UntilPerRestPerItem
	- OncePerShortRestPerItem

- ### StatItemSlot
	- Helmet
	- Breast
	- Cloak
	- MeleeMainHand
	- MeleeOffHand
	- RangedMainHand
	- RangedOffHand
	- Ring
	- Underwear
	- Boots
	- Gloves
	- Amulet
	- Ring2
	- Wings
	- Horns
	- Overhead
	- MusicalInstrument
	- VanityBody
	- VanityBoots
	- MainHand
	- OffHand

- ### StatsRollType
	- Attack
	- MeleeWeaponAttack
	- RangedWeaponAttack
	- MeleeSpellAttack
	- RangedSpellAttack
	- MeleeUnarmedAttack
	- RangedUnarmedAttack
	- SkillCheck
	- SavingThrow
	- RawAbility
	- Damage
	- MeleeOffHandWeaponAttack
	- RangedOffHandWeaponAttack
	- DeathSavingThrow
	- MeleeWeaponDamage
	- RangedWeaponDamage
	- MeleeSpellDamage
	- RangedSpellDamage
	- MeleeUnarmedDamage
	- RangedUnarmedDamage

- ### SummonDuration
	- UntilLongRest
	- Permanent

- ### SurfaceLayer
	- Ground
	- Cloud

- ### UnlockSpellType
	- Singular
	- AddChildren
	- MostPowerful

- ### ZoneShape
	- Cone
	- Square

</details>


## Functors
<details>
<summary>(Click to Expand)</summary>

- ### AdjustRoll
	- DESC
	- Arguments
		- **(Required)** Amount: Lua
		- Type: RollAdjustmentType
		- DamageType: Damage Type

- ### ApplyEquipmentStatus
	- DESC
	- Arguments
		- **(Required)** ItemSlot: StatItemSlot
		- **(Required)** StatusId: StatusId
		- Chance: Int
		- Duration: Lua
		- StatusSpecificParam1: String
		- StatusSpecificParam2: Int
		- StatusSpecificParam3: Int
		- StatsConditions: Conditions
		- RequiresConcentration: Boolean

- ### ApplyStatus
	- DESC
	- Arguments
		- **(Required)** StatusId: StatusId
		- Chance: Int
		- Duration: Lua
		- StatusSpecificParam1: String
		- StatusSpecificParam2: Int
		- StatusSpecificParam3: Int
		- StatsConditions: Conditions
		- RequiresConcentration: Boolean

- ### BreakConcentration
	- DESC

- ### CameraWait
	- DESC
	- Arguments
		- Arg1: Float

- ### Counterspell
	- DESC

- ### CreateConeSurface
	- DESC
	- Arguments
		- **(Required)** Radius: Float
		- **(Required)** Duration: Float
		- **(Required)** SurfaceType: Surface Type
		- IsControlledByConcentration: Boolean

- ### CreateExplosion
	- DESC
	- Arguments
		- SpellId: SpellId

- ### CreateSurface
	- DESC
	- Arguments
		- **(Required)** Radius: Float
		- **(Required)** Duration: Float
		- **(Required)** SurfaceType: Surface Type
		- IsControlledByConcentration: Boolean

- ### CreateWall
	- DESC

- ### CreateZone
	- DESC
	- Arguments
		- Shape: ZoneShape
		- Arg2: Float
		- Duration: Float
		- Arg4: String
		- Arg5: Boolean

- ### DealDamage
	- DESC
	- Arguments
		- **(Required)** Damage: Lua
		- DamageType: DamageTypeOrDealDamageWeaponDamageType
		- Magical: Magical
		- Nonlethal: Nonlethal
		- CoinMultiplier: Int
		- Tooltip: Guid
		- IgnoreDamageBonus: Boolean
		- IgnoreOnDamage: Boolean
		- ConsumeCoin: Boolean
		- IgnoreImmune: Boolean

- ### DisarmAndStealWeapon
	- DESC

- ### DisarmWeapon
	- DESC

- ### DoTeleport
	- DESC
	- Arguments
		- Arg1: Float

- ### Douse
	- DESC
	- Arguments
		- Radius: Float
		- Arg2: Float

- ### Drop
	- DESC
	- Arguments
		- Effect: String

- ### ExecuteWeaponFunctors
	- DESC
	- Arguments
		- WeaponType: ExecuteWeaponFunctorsType

- ### FireProjectile
	- DESC
	- Arguments
		- **(Required)** ProjectileTemplate: String

- ### Force
	- DESC
	- Arguments
		- **(Required)** Distance: Lua
		- Origin: ForceFunctorOrigin
		- Aggression: ForceFunctorAggression
		- ControlArc: Boolean
		- CanStand: Boolean

- ### GainTemporaryHitPoints
	- DESC
	- Arguments
		- **(Required)** Amount: Lua

- ### Kill
	- DESC

- ### MaximizeRoll
	- DESC
	- Arguments
		- **(Required)** DamageType: Damage Type

- ### Pickup
	- DESC
	- Arguments
		- Effect: String

- ### RegainHitPoints
	- DESC
	- Arguments
		- **(Required)** HitPoints: Lua
		- Type: ResurrectType

- ### RegainTemporaryHitPoints
	- DESC
	- Arguments
		- **(Required)** Amount: Lua

- ### RemoveAuraByChildStatus
	- DESC
	- Arguments
		- **(Required)** StatusId: StatusId

- ### RemoveStatus
	- DESC
	- Arguments
		- **(Required)** StatusId: StatusIdOrGroup

- ### RemoveStatusByLevel
	- DESC
	- Arguments
		- **(Required)** StatusId: StatusIdOrGroup
		- Level: Int
		- Ability: Ability

- ### RemoveUniqueStatus
	- DESC
	- Arguments
		- **(Required)** StatusId: StatusId

- ### ResetCombatTurn
	- DESC

- ### ResetCooldowns
	- DESC
	- Arguments
		- **(Required)** Type: SpellCooldownType

- ### RestoreResource
	- DESC
	- Arguments
		- **(Required)** ActionResource: String
		- **(Required)** Amount: LuaOrPercentage
		- Level: Int

- ### Resurrect
	- DESC
	- Arguments
		- Chance: Float
		- HealthPercentage: Float
		- Type: ResurrectTypes

- ### Sabotage
	- DESC
	- Arguments
		- Amount: Int

- ### SetAdvantage
	- DESC

- ### SetDamageResistance
	- DESC
	- Arguments
		- **(Required)** DamageType: Damage Type

- ### SetDisadvantage
	- DESC

- ### SetReroll
	- DESC
	- Arguments
		- Roll: Int
		- KeepNew: Boolean

- ### SetRoll
	- DESC
	- Arguments
		- **(Required)** Roll: Int
		- DistributionOrDamageType: RollAdjustmentTypeOrDamageType

- ### SetStatusDuration
	- DESC
	- Arguments
		- **(Required)** StatusId: StatusId
		- **(Required)** Duration: Float
		- ChangeType: SetStatusDurationType

- ### ShortRest
	- DESC

- ### Spawn
	- DESC
	- Arguments
		- **(Required)** TemplateId: Guid
		- AiHelper: String
		- StatusToApply1: StatusId
		- StatusToApply2: StatusId
		- StatusToApply3: StatusId
		- StatusToApply4: StatusId
		- ApplyLateJoinPenalty: Boolean

- ### SpawnExtraProjectiles
	- DESC
	- Arguments
		- ProjectileSpell: String

- ### SpawnInInventory
	- DESC
	- Arguments
		- **(Required)** TemplateId: Guid
		- Amount: Int
		- PlaceInInventory: Boolean
		- Equip: Boolean
		- AllowOffHand: Boolean
		- AiSpellOverride: String
		- StatusToApply1: String
		- StatusToApply2: String
		- StatusToApply3: String
		- StatusToApply4: String

- ### Stabilize
	- DESC

- ### Summon
	- DESC
	- Arguments
		- **(Required)** Template: Guid
		- Duration: SummonDurationOrInt
		- AiSpellOverride: SpellId
		- ExtendExistingConcentration: Boolean
		- StackId: String
		- StatusToApply1: StatusId
		- StatusToApply2: StatusId
		- StatusToApply3: StatusId
		- StatusToApply4: StatusId
		- LateJoinPenalty: Boolean
		- UseOwnerPassives: Boolean

- ### SummonInInventory
	- DESC
	- Arguments
		- **(Required)** TemplateId: Guid
		- Duration: SummonDurationOrInt
		- Amount: Int
		- EquipItem: Boolean
		- Equip: Boolean
		- AllowOffHand: Boolean
		- ExtendExistingConcentration: Boolean
		- AiSpellOverride: String
		- SpellContainer: String
		- StatusToApply1: String
		- StatusToApply2: String
		- StatusToApply3: String
		- StatusToApply4: String

- ### SurfaceChange
	- DESC
	- Arguments
		- **(Required)** SurfaceChange: Surface Change
		- Chance: Float
		- DetourMaxWaitTime: Float
		- Arg4: Float
		- Radius: Float

- ### SurfaceClearLayer
	- DESC
	- Arguments
		- Layer1: SurfaceLayer
		- Layer2: SurfaceLayer

- ### SwapPlaces
	- DESC
	- Arguments
		- Animation: String
		- Arg2: Boolean
		- Arg3: Boolean

- ### SwitchDeathType
	- DESC
	- Arguments
		- **(Required)** DeathType: Death Type

- ### TeleportSource
	- DESC
	- Arguments
		- FindValidPosition: Boolean
		- RotateTowardsTarget: Boolean

- ### TriggerRandomCast
	- DESC
	- Arguments
		- **(Required)** DC: Int
		- **(Required)** Delay: Float
		- RandomCastOutcome1: String
		- RandomCastOutcome2: String
		- RandomCastOutcome3: String
		- RandomCastOutcome4: String

- ### TutorialEvent
	- DESC
	- Arguments
		- Event: Guid

- ### Unlock
	- DESC

- ### Unsummon
	- DESC

- ### UseActionResource
	- DESC
	- Arguments
		- **(Required)** ActionResource: String
		- Amount: FloatOrPercentage
		- Level: Int
		- IgnoreResourceConsumeBoosts: Boolean

- ### UseAttack
	- DESC
	- Arguments
		- IgnoreChecks: Boolean
		- IgnoreBlindness: Boolean

- ### UseSpell
	- DESC
	- Arguments
		- **(Required)** SpellId: SpellId
		- IgnoreHasSpell: Boolean
		- IgnoreChecks: Boolean
		- Arg4: Boolean
		- SpellCastGuid: Guid
		- IgnoreBlindness: Boolean

</details>


## Boosts
<details>
<summary>(Click to Expand)</summary>

- ### AC
	- DESC
	- Arguments
		- **(Required)** AC: Int

- ### ACOverrideFormula
	- DESC
	- Arguments
		- **(Required)** AC: Int
		- **(Required)** Arg2: Boolean
		- Ability1: Ability
		- Ability2: Ability
		- Ability3: Ability

- ### Ability
	- DESC
	- Arguments
		- **(Required)** Ability: Ability
		- **(Required)** Amount: Int
		- Cap: Int
		- Arg4: Boolean

- ### AbilityFailedSavingThrow
	- DESC
	- Arguments
		- **(Required)** Ability: Ability

- ### AbilityOverrideMinimum
	- DESC
	- Arguments
		- **(Required)** Ability: Ability
		- **(Required)** Minimum: Int
		- Arg3: Boolean

- ### ActionResource
	- DESC
	- Arguments
		- **(Required)** Resource: String
		- **(Required)** Amount: Float
		- Level: Int
		- DieType: DieType

- ### ActionResourceBlock
	- DESC
	- Arguments
		- **(Required)** Resource: String
		- Level: Int

- ### ActionResourceConsumeMultiplier
	- DESC
	- Arguments
		- **(Required)** Resource: String
		- **(Required)** Multiplier: Float
		- **(Required)** Level: Int

- ### ActionResourceMultiplier
	- DESC
	- Arguments
		- **(Required)** Resource: String
		- **(Required)** Multiplier: Int
		- Level: Int

- ### ActionResourceOverride
	- DESC
	- Arguments
		- **(Required)** Resource: String
		- **(Required)** Amount: Float
		- Level: Int
		- DieType: DieType

- ### ActionResourcePreventReduction
	- DESC
	- Arguments
		- **(Required)** ActionResource: String
		- Level: Int

- ### ActionResourceReplenishTypeOverride
	- DESC
	- Arguments
		- **(Required)** ActionResource: String
		- **(Required)** ReplenishType: ResourceReplenishType

- ### ActiveCharacterLight
	- DESC
	- Arguments
		- **(Required)** Light: String

- ### AddProficiencyToAC
	- DESC

- ### AddProficiencyToDamage
	- DESC

- ### AdvanceSpells
	- DESC
	- Arguments
		- **(Required)** SpellId: SpellId
		- Arg2: Int

- ### Advantage
	- DESC
	- Arguments
		- **(Required)** Type: AdvantageContext
		- Arg2: String
		- Tag1: String
		- Tag2: String
		- Tag3: String

- ### AiArchetypeOverride
	- DESC
	- Arguments
		- **(Required)** Archetype: String
		- Arg2: Int

- ### AreaDamageEvade
	- DESC

- ### ArmorAbilityModifierCapOverride
	- DESC
	- Arguments
		- **(Required)** ArmorType: ArmorType
		- **(Required)** Cap: Int

- ### AttackSpellOverride
	- DESC
	- Arguments
		- **(Required)** AttackSpell: SpellId
		- OriginalSpell: SpellId

- ### Attribute
	- DESC
	- Arguments
		- **(Required)** Flags: AttributeFlags

- ### BlockAbilityModifierDamageBonus
	- DESC

- ### BlockAbilityModifierFromAC
	- DESC
	- Arguments
		- **(Required)** Ability: Ability

- ### BlockGatherAtCamp
	- DESC

- ### BlockRegainHP
	- DESC
	- Arguments
		- Type: ResurrectTypes

- ### BlockSomaticComponent
	- DESC

- ### BlockSpellCast
	- DESC
	- Arguments
		- Arg1: Float

- ### BlockTravel
	- DESC

- ### BlockVerbalComponent
	- DESC

- ### CanSeeThrough
	- DESC
	- Arguments
		- **(Required)** CanSeeThrough: Boolean

- ### CanShootThrough
	- DESC
	- Arguments
		- **(Required)** CanShootThrough: Boolean

- ### CanWalkThrough
	- DESC
	- Arguments
		- **(Required)** CanWalkThrough: Boolean

- ### CannotBeDisarmed
	- DESC

- ### CannotHarmCauseEntity
	- DESC
	- Arguments
		- **(Required)** Type: String

- ### CarryCapacityMultiplier
	- DESC
	- Arguments
		- **(Required)** Multiplier: Float

- ### CharacterUnarmedDamage
	- DESC
	- Arguments
		- **(Required)** Damage: Lua
		- DamageType: Damage Type

- ### CharacterWeaponDamage
	- DESC
	- Arguments
		- **(Required)** Amount: Lua
		- DamageType: Damage Type

- ### ConcentrationIgnoreDamage
	- DESC
	- Arguments
		- **(Required)** SpellSchool: SpellSchool

- ### ConsumeItemBlock
	- DESC

- ### CriticalDamageOnHit
	- DESC

- ### CriticalHit
	- DESC
	- Arguments
		- **(Required)** Type: CriticalHitType
		- **(Required)** Result: CriticalHitResult
		- **(Required)** When: CriticalHitWhen
		- Arg4: Float

- ### CriticalHitExtraDice
	- DESC
	- Arguments
		- **(Required)** ExtraDice: Int
		- AttackType: AttackType

- ### DamageBonus
	- DESC
	- Arguments
		- **(Required)** Amount: Lua
		- DamageType: Damage Type
		- Arg3: Boolean

- ### DamageReduction
	- DESC
	- Arguments
		- **(Required)** DamageType: AllOrDamageType
		- **(Required)** ReductionType: DamageReductionType
		- Amount: Lua

- ### DamageTakenBonus
	- DESC
	- Arguments
		- **(Required)** Lua: Amount
		- DamageType: Damage Type
		- Arg3: Boolean

- ### DarkvisionRange
	- DESC
	- Arguments
		- **(Required)** Range: Float

- ### DarkvisionRangeMin
	- DESC
	- Arguments
		- **(Required)** Range: Float

- ### DarkvisionRangeOverride
	- DESC
	- Arguments
		- **(Required)** Range: Float

- ### Detach
	- DESC

- ### DetectDisturbancesBlock
	- DESC
	- Arguments
		- **(Required)** Arg1: Boolean

- ### DialogueBlock
	- DESC

- ### Disadvantage
	- DESC
	- Arguments
		- **(Required)** Type: AdvantageContext
		- Arg2: String
		- Tag1: String
		- Tag2: String
		- Tag3: String

- ### DodgeAttackRoll
	- DESC
	- Arguments
		- **(Required)** Arg1: Int
		- **(Required)** Arg2: Int
		- Status: StatusIdOrGroup

- ### DownedStatus
	- DESC
	- Arguments
		- **(Required)** StatusId: StatusId
		- Priority: Int

- ### DualWielding
	- DESC
	- Arguments
		- **(Required)** DW: Boolean

- ### EnableBasicItemInteractions
	- DESC

- ### EntityThrowDamage
	- DESC
	- Arguments
		- **(Required)** Die: String
		- DamageType: Damage Type

- ### ExpertiseBonus
	- DESC
	- Arguments
		- **(Required)** Skill: SkillType

- ### FactionOverride
	- DESC
	- Arguments
		- **(Required)** Faction: String

- ### FallDamageMultiplier
	- DESC
	- Arguments
		- **(Required)** Multiplier: Float

- ### GameplayLight
	- DESC
	- Arguments
		- **(Required)** Distance: Float
		- **(Required)** Arg2: Boolean
		- Arg3: Float
		- Sunlight: Boolean

- ### GameplayObscurity
	- DESC
	- Arguments
		- **(Required)** Obscurity: Float

- ### GuaranteedChanceRollOutcome
	- DESC
	- Arguments
		- **(Required)** Arg1: Boolean

- ### HalveWeaponDamage
	- DESC
	- Arguments
		- **(Required)** Ability: Ability

- ### HiddenDuringCinematic
	- DESC

- ### HorizontalFOVOverride
	- DESC
	- Arguments
		- **(Required)** FOV: Float

- ### IgnoreDamageThreshold
	- DESC
	- Arguments
		- **(Required)** DamageType: AllOrDamageType
		- **(Required)** Threshold: Int

- ### IgnoreEnterAttackRange
	- DESC

- ### IgnoreFallDamage
	- DESC

- ### IgnoreLeaveAttackRange
	- DESC

- ### IgnoreLowGroundPenalty
	- DESC
	- Arguments
		- **(Required)** RollType: StatsRollType

- ### IgnorePointBlankDisadvantage
	- DESC
	- Arguments
		- **(Required)** Flags: WeaponFlags

- ### IgnoreResistance
	- DESC
	- Arguments
		- **(Required)** DamageType: Damage Type
		- **(Required)** Flags: ResistanceBoostFlags

- ### IgnoreSurfaceCover
	- DESC
	- Arguments
		- **(Required)** SurfaceType: String

- ### IncreaseMaxHP
	- DESC
	- Arguments
		- **(Required)** Amount: String

- ### Initiative
	- DESC
	- Arguments
		- **(Required)** Initiative: Int

- ### IntrinsicSourceProficiency
	- DESC

- ### IntrinsicSummonerProficiency
	- DESC

- ### Invisibility
	- DESC

- ### Invulnerable
	- DESC

- ### ItemReturnToOwner
	- DESC

- ### JumpMaxDistanceBonus
	- DESC
	- Arguments
		- **(Required)** Bonus: Float

- ### JumpMaxDistanceMultiplier
	- DESC
	- Arguments
		- **(Required)** Multiplier: Float

- ### LeaveTriggers
	- DESC

- ### Lock
	- DESC
	- Arguments
		- DC: Guid

- ### Lootable
	- DESC

- ### MaximizeHealing
	- DESC
	- Arguments
		- **(Required)** Direction: HealingDirection
		- Type: ResurrectType

- ### MaximumRollResult
	- DESC
	- Arguments
		- **(Required)** RollType: StatsRollType
		- **(Required)** MinResult: Int

- ### MinimumRollResult
	- DESC
	- Arguments
		- **(Required)** RollType: StatsRollType
		- **(Required)** MinResult: Int

- ### MonkWeaponAttackOverride
	- DESC

- ### MonkWeaponDamageDiceOverride
	- DESC
	- Arguments
		- **(Required)** Arg1: Lua

- ### MovementSpeedLimit
	- DESC
	- Arguments
		- **(Required)** Type: MovementSpeedType

- ### NoAOEDamageOnLand
	- DESC

- ### NoDamageOnThrown
	- DESC

- ### NonLethal
	- DESC

- ### NullifyAbilityScore
	- DESC
	- Arguments
		- **(Required)** Ability: Ability

- ### ObjectSize
	- DESC
	- Arguments
		- **(Required)** Size: Int

- ### ObjectSizeOverride
	- DESC
	- Arguments
		- **(Required)** Size: String

- ### PhysicalForceRangeBonus
	- DESC
	- Arguments
		- **(Required)** Arg1: String

- ### Proficiency
	- DESC
	- Arguments
		- **(Required)** Arg1: ProficiencyGroupFlags
		- Arg2: ProficiencyGroupFlags
		- Arg3: ProficiencyGroupFlags

- ### ProficiencyBonus
	- DESC
	- Arguments
		- **(Required)** Type: ProficiencyBonusBoostType
		- AbilityOrSkill: AbilityOrSkill

- ### ProficiencyBonusIncrease
	- DESC
	- Arguments
		- **(Required)** Amount: Int

- ### ProficiencyBonusOverride
	- DESC
	- Arguments
		- **(Required)** Bonus: Lua

- ### ProjectileDeflect
	- DESC
	- Arguments
		- Type1: String
		- Type2: String

- ### ReceivingCriticalDamageOnHit
	- DESC
	- Arguments
		- Arg1: Float

- ### RedirectDamage
	- DESC
	- Arguments
		- **(Required)** Multiplier: Float
		- DamageTypeOut: Damage Type
		- DamageTypeIn: Damage Type
		- RedirectToDamageSource: Boolean

- ### ReduceCriticalAttackThreshold
	- DESC
	- Arguments
		- **(Required)** Threshold: Int
		- StatusId: StatusIdOrGroup

- ### Reroll
	- DESC
	- Arguments
		- **(Required)** RollType: StatsRollType
		- **(Required)** RollBelow: Int
		- **(Required)** RollAlways: Boolean

- ### Resistance
	- DESC
	- Arguments
		- **(Required)** DamageType: AllOrDamageType
		- **(Required)** ResistanceBoostFlags: ResistanceBoostFlags

- ### RollBonus
	- DESC
	- Arguments
		- **(Required)** RollType: StatsRollType
		- **(Required)** Bonus: Lua
		- AbilityOrSkill: AbilityOrSkill

- ### Savant
	- DESC
	- Arguments
		- **(Required)** SpellSchool: SpellSchool

- ### ScaleMultiplier
	- DESC
	- Arguments
		- Multiplier: Float

- ### SightRangeAdditive
	- DESC
	- Arguments
		- **(Required)** Range: Float

- ### SightRangeMaximum
	- DESC
	- Arguments
		- **(Required)** Range: Float

- ### SightRangeMinimum
	- DESC
	- Arguments
		- **(Required)** Range: Float

- ### SightRangeOverride
	- DESC
	- Arguments
		- **(Required)** Range: Float

- ### Skill
	- DESC
	- Arguments
		- **(Required)** Skill: SkillType
		- **(Required)** Amount: Lua

- ### SoundsBlocked
	- DESC

- ### SourceAdvantageOnAttack
	- DESC
	- Arguments
		- Arg1: Float

- ### SourceAllyAdvantageOnAttack
	- DESC

- ### SpellResistance
	- DESC
	- Arguments
		- **(Required)** Resistance: ResistanceBoostFlags

- ### SpellSaveDC
	- DESC
	- Arguments
		- **(Required)** DC: Int

- ### StatusImmunity
	- DESC
	- Arguments
		- **(Required)** StatusId: StatusIdOrGroup
		- Tag1: String
		- Tag2: String
		- Tag3: String
		- Tag4: String
		- Tag5: String

- ### Tag
	- DESC
	- Arguments
		- **(Required)** Tag: String

- ### TemporaryHP
	- DESC
	- Arguments
		- **(Required)** Amount: Lua

- ### TwoWeaponFighting
	- DESC

- ### UnarmedMagicalProperty
	- DESC

- ### UnlockInterrupt
	- DESC
	- Arguments
		- **(Required)** Interrupt: Interrupt

- ### UnlockSpell
	- DESC
	- Arguments
		- **(Required)** SpellId: SpellId
		- Type: UnlockSpellType
		- SpellGuid: String
		- Cooldown: SpellCooldownType
		- Ability: Ability

- ### UnlockSpellVariant
	- DESC
	- Arguments
		- **(Required)** Modification1: Lua
		- Modification2: Lua
		- Modification3: Lua
		- Modification4: Lua
		- Modification5: Lua
		- Modification6: Lua
		- Modification7: Lua
		- Modification8: Lua
		- Modification9: Lua
		- Modification10: Lua
		- Modification11: Lua
		- Modification12: Lua
		- Modification13: Lua
		- Modification14: Lua
		- Modification15: Lua
		- Modification16: Lua

- ### UseBoosts
	- DESC
	- Arguments
		- **(Required)** Boosts: StatsFunctors

- ### VoicebarkBlock
	- DESC

- ### WeaponAttackRollAbilityOverride
	- DESC
	- Arguments
		- **(Required)** Ability: AbilityOrAttackRollAbility

- ### WeaponAttackRollBonus
	- DESC
	- Arguments
		- **(Required)** Amount: Lua

- ### WeaponAttackTypeOverride
	- DESC
	- Arguments
		- **(Required)** Type: AttackType

- ### WeaponDamage
	- DESC
	- Arguments
		- **(Required)** Amount: Lua
		- **(Required)** DamageType: Damage Type
		- Arg3: Boolean

- ### WeaponDamageDieOverride
	- DESC
	- Arguments
		- **(Required)** DamageDie: String

- ### WeaponDamageResistance
	- DESC
	- Arguments
		- **(Required)** DamageType1: Damage Type
		- DamageType2: Damage Type
		- DamageType3: Damage Type

- ### WeaponDamageTypeOverride
	- DESC
	- Arguments
		- **(Required)** DamageType: Damage Type

- ### WeaponEnchantment
	- DESC
	- Arguments
		- **(Required)** Enchantment: Int

- ### WeaponProperty
	- DESC
	- Arguments
		- **(Required)** Flags1: WeaponFlags

- ### Weight
	- DESC
	- Arguments
		- **(Required)** Weight: Float

- ### WeightCategory
	- DESC
	- Arguments
		- **(Required)** Category: Int

</details>


## Description Params
<details>
<summary>(Click to Expand)</summary>

- ### ApplyStatus
	- DESC
	- Arguments
		- **(Required)** StatusId: StatusId
		- Chance: Int
		- Duration: Lua
		- StatusSpecificParam1: String
		- StatusSpecificParam2: Int
		- StatusSpecificParam3: Int
		- StatsConditions: Conditions
		- RequiresConcentration: Boolean

- ### DealDamage
	- DESC
	- Arguments
		- **(Required)** Damage: Lua
		- DamageType: DamageTypeOrDealDamageWeaponDamageType
		- Magical: Magical
		- Nonlethal: Nonlethal
		- CoinMultiplier: Int
		- Tooltip: Guid

- ### Distance
	- DESC
	- Arguments
		- **(Required)** Distance: Float

- ### GainTemporaryHitPoints
	- DESC
	- Arguments
		- **(Required)** Amount: Lua

- ### LevelMapValue
	- DESC
	- Arguments
		- **(Required)** LevelMap: String

- ### RegainHitPoints
	- DESC
	- Arguments
		- **(Required)** HitPoints: Lua
		- Tooltip: Guid

</details>