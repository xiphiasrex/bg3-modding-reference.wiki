# Stats Quick Reference
> Common information for Conditions/Functors/Boosts used in things like Spells, Passives, Statuses, etc.
Do **NOT** mistake this as a comprehensive listing of all data, rather as a cheatsheet with common things.
You can use this as a starting point to search in linked pages or existing game data for additional solutions.


## Basic Structure
### Functors 
- Format: `CastEvent[TARGETING:IF(ConditionResult|khn):Functor(TARGETING,arg1,,arg3)];`
- Ex: `TARGET:IF(IsLightThrownObject(context.HitDescription.ThrownObject, false)):DealDamage(1,Bludgeoning);`
- Ex2: `CastOffhand[GROUND:DealDamage(OffhandMeleeWeapon, OffhandMeleeWeaponDamageType)];`
- Used in fields like SpellProperties, SpellSuccess, OnApplyFunctors, StatFunctors, etc.


### Boosts 
- Format: `IF(ConditionResult|khn):Boost(arg1,,arg3);`
- Ex: `IF(IsAttackType(AttackType.MeleeWeaponAttack)):CharacterWeaponDamage(2);`
- Used in fields like Status/Passive Boosts or BoostsOnEquip, etc.


### Optional components
- **CastEvent**
  - Only for functors in spells that have multiple casts (offhand, multi-attack, etc.)
- **TARGETING**
  - Only included if there is a need to adjust default targeting
- **IF** 
  - Only included if functors execution is conditional
  - Only applies to immediate Functor/Boost after it, you must repeat conditions if they should 
    apply to multiple boosts/functors


---
## Targeting
### Used in spells to control what expressions are executed based on target rules
- `GROUND`
  - Executes expressions targeting ground/floor
- `TARGET`
  - Executes for direct target of a spell
- `AOE`
  - Executed for entities in an area effect (projectiles and explosions) 
- `AI_IGNORE`
  - AI behavior calculations ignore this expression
- `AI_ONLY`
  - AI behavior calculations use this expression, but it is not actually executed


### Used inside functors
- `SELF`
  - Changes target to be the Source entity
- `SWAP`
  - Changes targeting so Target and Source swap
- `OBSERVER_SOURCE`
  - Interrupt specific
  - For source of interrupt context
- `OBSERVER_TARGET`
  - Interrupt specific
  - For target of interrupt context
- `OBSERVER_OBSERVER`
  - Interrupt specific
  - For entity that has interrupt


---
## Conditions & Khonsu
> In general conditions need to resolve to a ConditionResult, which is a wrapper for a true/false 
value and error message. These are used to control if a particular Boost is applied or Functor is executed. 
Also used in some places like TargetConditions, OnApplyConditions, RemoveConditions, etc.


### Existing Conditions in base game
- [thoth conditions](https://gist.github.com/Norbyte/5628f9787b39741bfbe0918be4c823c2#file-funcs-cs-L10)
  - These are "hard-coded" condition functions
- [CommonConditions.khn](https://bg3.norbyte.dev/search?iid=Mods/Shared/Scripts/thoth/helpers/CommonConditions.khn)
- [CommonConditionsDev.khn](https://bg3.norbyte.dev/search?iid=Mods/Shared/Scripts/thoth/helpers/CommonConditionsDev.khn)


### Structure & Examples
#### ConditionResults
- `ConditionResult(result == AdvantageState.Advantage, {ConditionError("NotAdvantage")}, {ConditionError("Advantage")})`
- Contains the result true/false value, then messages for true and false result
  - "Must have Advantage against target."
  - "Can't have Advantage against target."
- thoth conditions and many (but not all) CommonCondition functions return a ConditionResult
- You can combine logic and wrap in a ConditionResult and/or combine ConditionResults using boolean expressions


#### Boolean Expression Basics
- Order or operations is important, in general `and` and `&` process before `or` and `|`
  - Expression `A and B or C` is true if BOTH `A` and `B` are true, or `C` is true
  - Expression `A and (B or C)` is true if `A` and either of `B` and `C` are true 


### Creating your own condition helpers
- [mod.io guide for adding scripts](https://mod.io/g/baldursgate3/r/adding-khonsu-khn-condition-scripts)
- Make sure your file has an extension of .khn as Windows may hide the "real" extension and make 
  the file .khn.txt
- Like other areas, best practices it so make unique names.  
  Using a prefix for username or mod is recommended
  - `function XR_MyNewCondition(entity, value)`
- Look at CommonConditions or scripts from other mods to see examples of how to structure functions


### Syntax differences for Conditions in Stats vs Khonsu files
- In Stats for logic operations use `and`, `or`, and `not`
  - `IsWeaponAttack() and not IsMiss()`
- In Khonsu scripts
  - Generally when **not** working with ConditionResults use `and`, `or`, and `not`
    - `rollSuccess and ((value == 1) or (context.InterruptedRoll.Difficulty > value))`
  - When working with ConditionResults use `&`, `|`, and `~`
    - `Character(entity) & ~(IsInorganic(entity) | Tagged('UNDEAD', entity) | Tagged('GHOST', entity))`


### Context Data
Depending on the "context" (casting a spell, processing an interrupt, applying a status, etc.) 
different information is available for conditions.

#### Common entity references
- `context.Source`
  - The entity taking an action
  - It is important to consider what type of action is happening in the context.  
    If a player passive `StatsFunctorContext` is:
    - `OnAttack` - Triggers when the player attacks
      - The Player is `context.Source` and the enemy is `context.Target`
    - `OnAttacked` - Triggers when the player is attacked
      - The Player is `context.Target` and the enemy is `context.Source`
- `context.Target`
  - The entity that is the target of whatever action is occurring
- `context.Observer`
  - Interrupt specific for entity that has the interrupt
- Entities have fields/functions accessible such as:
  - `Level`
  - `ProficiencyBonus`
  - `HP`
  - `MaxHP`
  - `TemporaryHP`
  - `GetClassLevel(Class)`
  - `GetPassiveSkill(Skill)`
  - `HasAnyResistances({DamageTypes}, ResistanceType))`
  - `Strength`
  - `Athletics`


#### Other data frequently used
- `context.HitDescription`
  - Has fields/functions like:
    - `GetDamageDoneForType(DamageTypes)`
    - `IsHit`
    - `IsMiss`
    - `IsKillingBlow`
    - `IsCritical`
    - `ThrownObject`
- `context.AttackDescription`
  - Has fields/functions like:
    - `GetDamageDoneForType(damageType)`
    - `TotalDamageDone`
    - `InitialHPPercentage`
    - `AttackType`


#### Interrupt Specific
- `context.InterruptedRoll`
  - Used in many interrupts to check if altering a roll or re-rolling would have a meaningful impact
  - Has fields like:
    - `Total`
    - `Difficulty`
    - `RollCritical `
    - `RollType`


#### There are many others!  Review existing conditions or log context data to see additional fields


---
## Functors & Boosts
### Reference for Boosts/Functors in base game
- [LSLibDefinitions](https://github.com/Norbyte/lslib/blob/master/LSLibDefinitions.xml)
- Functors `Function Type="Functor"`
- Boosts `Function Type="Boost"`
- Tooltips/Descriptions `Function Type="DescriptionParams"`


### Structure
- `BoostOrFunctorName(arg1,arg2,,arg4);`
- Check LSLibDefinitions to see parameters required/accepted
- If Arg Type is something like Int, Float, String, etc. it won't support other types
- Args that are enumerations you can lookup to see supported types, `<Enumeration Name="SkillType">`
- You can skip an input by just adding commas `,,`
  - `ApplyStatus(POTION_OF_POISON,100,10,,,,not SavingThrow(Ability.Constitution, 13));`
  - Note that some inputs will not allow this, for example the 5th input for `DealDamage` will _not_ allow
    null input, you must add a 0 to skip that argument
  - `DealDamage(2d4, Psychic,Magical,,0,,true);`
- Lua args support some additional types of input (see next section)


### Lua Input Parameters
#### Entity References for Lua Input
- `Cause`
- `Target`
- `Owner`


#### Entity Properties & Functions
- These can be accessed as `Cause.StrengthModifier` or just `StrengthModifier` depending on context
- `StrengthModifier`
- `DexterityModifier`
- `ConstitutionModifier`
- `IntelligenceModifier`
- `WisdomModifier`
- `CharismaModifier`
- `CurrentHP`
- `MaxHP`
- `UnarmedMeleeAbilityModifier`
- `SpellCastingAbilityModifier`
- `UnarmedDamage`
- `ProficiencyBonus`
- `LevelMapValue`
- `ClassLevel`
- `ResourceRoll`
- `STATUS.Duration`


#### Other Values
- `DamageDone`


---
## Spells
### Spell Container Setup
#### Container Spell
- Populate ContainerSpells with the child spells you want unlocked by default
- Set spell flag IsLinkedSpellContainer
#### Child Spells
- Set SpellContainerID to the container spell


---
## Interrupts
TBD
