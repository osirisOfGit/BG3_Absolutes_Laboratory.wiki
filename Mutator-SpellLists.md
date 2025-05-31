# Spell List Mutators

This mutator is intended to enable heavily guided randomness in NPC's spell lists that can both mimic existing progression-based lists and include your own customizations

## Spell List Designer

## Mutator

In the mutator itself, you can design multiple Spell List Groups, which are groups of Leveled Pools.

<img src="./resources/Mutators/SpellLists/SpellGroupsAndPools.png" alt="Spell Groups and Leveled Pools overview" width="50%" />

In each pool you'll define an Anchor level, which is the minimum level an entity must be to be eligible for that pool - that pool will apply to that entity up to level 30 or until the
next anchor level in the group, whichever comes first. 

For example, in the above screenshot there are two level pools - the way this is configured, any entity that is level 1-4 will be eligible for the first pool, 
and any that are level 5 or above are eligible for the second pool.

This approach allows you to simulate (optional) multiclassing - in the same example, you can see we defined both of our Death and Life Cleric spell lists - this does NOT mean
the entity will receive both - rather, they will randomly recieve one of them.

The same assignment will happen at level 5, but with a bit of a twist - if the entity receives the same list they received at Level 1, they will continue with that spell list as normal; 
however, if they receive a different list, they'll start from that list at level 1.

For example, if the entity was assigned Death Cleric at level 1, they'd receive the spells from that list for levels 1-4.

If they're assigned Death Cleric again, they'll receive level 5 spells, and continue in that order.

If they're assigned Assassain, they'll only receive Assassain's level 1 spells at level 5, level 2 spells at level 6, and so on.

This means you could also set up a pool that dips into a multiclass and comes back out to continue the main progression by setting a third spell pool at level 7 for Death/Life cleric again - at that point, they'll continue with the last level they were at for that list, which in this case was level 5.

## Group Settings
