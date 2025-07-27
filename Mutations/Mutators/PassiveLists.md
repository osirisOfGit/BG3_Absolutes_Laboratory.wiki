# Passive List Mutators

#### Dependency On: [Spell Lists](https://github.com/osirisOfGit/BG3_Absolutes_Laboratory/wiki/SpellLists) || Transient: No || Additive Behavior - All groups will be combined into one large pool, which will be pulled from randomly post-filter
---

## List Designer

![Passive List Designer](./resources/Mutators/PassiveLists/PassiveLists.png)

This interface is built via the same factory as [Spell Lists](https://github.com/osirisOfGit/BG3_Absolutes_Laboratory/wiki/SpellLists), so only the differences are notated here.

- There is no Cast On Level Load/Combat Start, because, ya know, passives
- No spell browser for the same reason
- Direct dependencies on specific Spell Lists can be added in the center part of the middle window.
	- This feature was added here, unlike for (Sub)class and Progression Mutators, as the worth of a Passive differs greatly depending on the spells available to an entity - as such, it's less the "archetype" and more the actual spells given to an entity that matter. It's also specified in this list to ensure cohesion between different Mutations, instead of making users specify the same dependencies over and over.
- That's it!

## Mutator

![Passive List Mutator](./resources/Mutators/PassiveLists/PassiveListMutator.png)

This is designed very similarily to [Spell Lists](https://github.com/osirisOfGit/BG3_Absolutes_Laboratory/wiki/SpellLists) again, so only the differences are notated:
- There are no level pools - instead, the mutator checks the combined levels of the linked Spell Lists that were assigned and uses that to determine what level to use for the given list
	- If there are no Linked Spell lists, the entity level will be used instead
- There are no criteria due to the Spell List dependency

### Demo

https://github.com/user-attachments/assets/c0aec0fb-0bcb-4428-b50e-33e7ce7b6a9a

#### Sample Logs
```
[DEBUG] (S) ==== Starting mutator PassiveList (priority 13) ====
[DEBUG] (S) List Passive List was added to the pool due to having Spell List Dependency d4e2edc8-87c2-4ab2-beab-4e6e58bee1d6 being present (removing all passive lists that don't have dependencies from the pool)
[DEBUG] (S) Adding loose passive MAG_Fire_ApplyBurningOnFireDamage_Passive
[DEBUG] (S) Adding loose passive MAG_Fire_Heat_Convergence_Passive
[DEBUG] (S) Adding loose passive Dragonborn_Resistance_Fire
[DEBUG] (S) Applying levels 1 to 1 of list Passive List
[DEBUG] (S) Adding guaranteed passive BardSpellcasting
[DEBUG] (S) Adding guaranteed passive BardicInspiration
[DEBUG] (S) Adding guaranteed passive HexWarrior
[DEBUG] (S) Adding guaranteed passive HexWarriorTechnical
[DEBUG] (S) Adding guaranteed passive UnlockedSpellSlotLevel1
[DEBUG] (S) Giving 1 random passives out of 0 from level 1
[DEBUG] (S) ==== Finished mutator PassiveList in 0ms ====
```
