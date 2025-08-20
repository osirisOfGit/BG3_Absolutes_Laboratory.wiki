# Health Mutator

#### Dependency On: [Level](https://github.com/osirisOfGit/BG3_Absolutes_Laboratory/wiki/Level) || Transient: No (Base game is too inconsistent to trust) || Additive: No
---

![Health Mutator Overview](./resources/Mutators/Health/Health.png)

This is a conceptually simple mutator that allows for some unique complexity - namely, it allows you to define Health curves for different mob types of different character levels in different game levels, which can be previewed using the button showed above.

The Modifiers are _additive_ to the base amount, but also allow setting negative and decimal values, allowing you to define the curve exactly as you wish.

### Implementation Notes
- Current health will be changed in accordance with the max health increase - meaning, if the entity's health is 7/10, and the max health is set to 20, the current health will be updated to 14 (70% of 20)
- This is done by directly changing the `Health` Entity component, making this mutator transient

### Demo

https://github.com/user-attachments/assets/e07bf24c-869b-46a6-8cc5-440fcb412ce5

#### Sample Logs
```
[DEBUG] (S) ==== Starting mutator Health (priority 10) ====
[DEBUG] (S) Changed max from 13 -> 14, current from 13 -> 14
[DEBUG] (S) ==== Finished mutator Health in 0ms ====
```
