# StatsFunctorContexts Reference (WIP)
Information on which entity is context.Target and context.Source in each StatsFunctorContext.

## StatsFunctorContexts

- ### OnCast
    - Passive owner casts a spell
        - context.Target = Passive owner
        - context.Source = Passive owner
    - Notes: Happens before `OnAttack`

- ### OnCastResolved
    - Passive owner finishes casting a spell
	    - context.Target = Passive owner
    - Notes: Happens after `OnCast`, `OnAttack`

- ### OnProjectileExploded
    - Passive owner's Projectile Explodes
	    - context.Target = Passive owner
    - Notes: When projectile lands

- ### OnAttack
    - Passive owner attacks
        - context.Target = Target of the attack
        - context.Source = Passive owner
    - Notes: Assume that every spell counts as an attack.

- ### OnAttacked
    - Passive owner is attacked
        - context.Target = Passive owner
        - context.Source = Source of the attack
    - Notes: Assume that every spell counts as an attack.

- ### OnDamage
    - Passive owner deals damage
        - context.Target = Target of the damage
        - context.Source = Passive owner
    - Notes: Can loop, use conditions. `DealDamage` has an argument to not trigger this.

- ### OnDamaged 
    - Passive owner is damaged
        - context.Target = Passive owner
        - context.Source = Source of the damage
    - Notes: Can loop, use conditions. `DealDamage` has an argument to not trigger this.

- ### OnDamagePrevented
    - Target prevents all damage done by Passive owner
        - context.Target = Target of the damage
        - context.Source = Passive owner
    - Notes: Can check `DeathType` for damage type.

- ### OnDamagedPrevented
    - Damage is prevented on Passive owner
        - context.Target = Passive owner
        - context.Source = Damage Source
    - Notes: Can check `DeathType` for damage type.

- ### OnStatusApply
    - Passive owner applies a status
        - context.Target = Reciever of the status
        - context.Source = Passive Owner
    - Notes: Can loop, use conditions for specific statuses. Includes 0 duration statuses.

- ### OnStatusApplied
    - Status applied to Passive owner
        - context.Target = Passive owner
        - context.Source =  Source of the status
    - Notes: Notes: Can loop, use conditions for specific statuses. There are statuses applied in the background by the engine e.g. `FLANKED`, `INSURFACE`

- ### OnStatusRemove
    - Passive owner removes a status
        - context.Target = Target status was removed from
        - context.Source = Passive owner
    - Notes: Not on time out or concentration breaking.

- ### OnStatusRemoved
    - Status removed from Passive owner
        - context.Target = Passive owner
        - context.Source* = Entity that removed status
    - Notes: No Source on time out or concentration breaking. There are statuses applied in the background by the engine e.g. `FLANKED`, `INSURFACE`

- ### OnHeal
    - Passive owner heals something
        - context.Target = Heal Target
        - context.Source  = Passive owner
    - Notes: Healing needs to come from a spell or status.

- ### OnHealed
    - Passive owner is healed
        - context.Target = Passive owner
        - context.Source = Heal Source
    - Notes: Healing needs to come from a spell or status.

- ### OnAbilityCheck
    - Passive owner rolls an SkillCheck or AbilityCheck
        - context.Target = Target of the Check
        - context.Source = Passive owner*
    - Notes: Passive owner is `context.Target` in `Conditions`. 

- ### OnActionResourcesChanged
    - Passive owner spends or gains a resource
        - context.Target = Passive owner
        - context.Source = Passive owner*
    - Notes: `context.Source` in `StatsFunctorConditions`, either one in `StatsFunctors`. Once if several are changed at the same time. Turn based required for Action and Movement to be used. Beware, moving rapidly triggers this.
  
- ### OnMovedDistance
    - Passive owner moves
        - context.Target = Passive owner*
        - context.Source =  Passive owner
    - Notes: `context.Source` in `StatsFunctorConditions`, either in `StatsFunctors`. `SELF` for Functors like DealDamage and ApplyStatus. Not triggered by jump and rush spells. 

- ### OnPush
    - Passive owner pushes entity
        - context.Target = Push Target
        - context.Source = Passive owner
    - Notes: Happen on landing.

- ### OnPushed
    - Passive owner is pushed
        - context.Target = Passive owner
        - context.Source = Push Source
    - Notes: Happen on landing.

- ### OnSurfaceEnter
    - Passive owner enters a Surface
        - context.Target = Passive owner
        - context.Source = Passive owner*
    - Notes: `context.Source` in `StatsFunctorConditions`, either in `StatsFunctors`. Does not trigger going from one surface to another.

- ### OnTurn
    - Start of the Passive owners turn
        - context.Target = Passive owner
        - context.Source = Passive owner
    - Notes: Turn based required. Use a status for real time.

- ### OnRound
    - Start of a new round
        - context.Target = Passive owner
        - context.Source = Passive owner
    - Notes: Turn based required.

- ### OnCombatStarted
    - Start of combat
        - context.Target = Passive owner
        - context.Source = Passive owner
    - Notes: Not when joining existing combat.

- ### OnCombatEnded
    - End of combat
        - context.Target = Passive owner
        - context.Source = Passive owner*
    - Notes: `context.Source` in `StatsFunctorConditions`, either in `StatsFunctors`.

- ### OnInventoryChanged`  - Item is added to or rearranged inside Passive owner
        - context.Target = Passive owner
        - context.Source = Passive owner*
    - Notes: `context.Source` in `StatsFunctorConditions`, either in `StatsFunctors`.

- ### OnEquip
    - Passive owner equips or unequips an item
        - context.Target = Item
        - context.Source = Passive owner
    - Notes: Highly recommend using Osiris for applying and removing item statuses over this. Conditions for `ApplyStatus` are ignored in `StatsFunctors`. Works for `ApplyStatus(SELF..)`.

- ### OnConsumed
    - Passive owner consumes an item
        - context.Target = Consumed item
        - context.Source = Passive owner
    - Notes: Can check tags on item.

- ### OnProficiencyChange`  - Passive owner gains or loses proficiency (Instruments, Weapons)
        - context.Target = Passive owner
    - Notes: `ApplyStatus` will not have a Source.

- ### OnObscurityChanged
    - Passive owner's obscurity changes
        - context.Target = Passive owner
        - context.Source =  Passive owner
    - Notes: `ApplyStatus` will not have a Source.

- ### OnShortRest
    - On Short Rest
        - context.Target = Passive owner
        - context.Source = Passive owner*
    - Notes: `context.Source` in `StatsFunctorConditions`, either in `StatsFunctors`.

- ### OnLongRest
    - On Long Rest
        - context.Target = Passive owner
        - context.Source = Passive owner*
    - Notes: `context.Source` in `StatsFunctorConditions`, either in `StatsFunctors`.

- ### OnCreate
    - The passive or another passive is added.
        - context.Target = Passive owner
        - context.Source = Passive owner*
    - Notes: `context.Source` in `Conditions`, either in `StatsFunctors`. Triggers when a toggle passive is added not when toggled on. Can loop if applying a status that has a passive.

### Extra
- ### OnInterruptUsed`
- Notes:

- ### OnEntityAttackedWithinMeleeRange
    - Entity is attacked within range of passive owner
        - `StatsFunctorConditions`
            - context.Target = Target of the attack*
            - context.Source = Source of the attack*
            - context.Observer = Passive owner*
        - `StatsFunctors`
            - context.Target = Target of the attack
            - context.Source = Passive owner
    - Notes: Passive owner can't be target or attacker. `UseSpell()` and `UseAttack()` can be used. `DealDamage()`, `ApplyStatus()` not compatible. Combat required.

- ### OnEntityAttackingWithinMeleeRange
    - Entity is attacking within range of passive owner
        - `StatsFunctorConditions`
            - context.Target = Target of the attack*
            - context.Source = Source of the attack*
            - context.Observer = Passive owner*
        - `StatsFunctors`
            - context.Target = Source of the attack
            - context.Source = Passive owner
    - Notes: Passive owner can't be target or attacker. `UseSpell()` and `UseAttack()` can be used. `DealDamage()`, `ApplyStatus()` not compatible. Combat required.

- ### OnLeaveAttackRange
    - Entity leaves attack range of passive owner
        - context.Target = Entity
        - context.Source = Passive owner
    - Notes: Entity has to be the one moving. Melee weapon set has to be active. Combat required. Displays the same red arrow as Opportunity Attack. Tested with `UseAttack()`.

- ### OnEnterAttackRange
    - Entity enters attack range of passive owner
        - context.Target = Entity
        - context.Source = Passive owner
    - Notes: Entity has to be the one moving. Melee weapon set has to be active. Combat required. Displays the same red arrow as Opportunity Attack. Tested with `UseAttack()`.

## Acknowledgements
- Special thanks to BlueSatin, FoxyEllie and XiphasRex