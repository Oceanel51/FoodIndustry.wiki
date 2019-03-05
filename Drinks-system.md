After 0.16.31 added "**Drinks consumption system**"

Positive Drinking value influences Energy consumption **-30%** (default, can be changed in the settings)

Drinks consumption depends on player activity (similar to Energy consumption):
- walking
- mining
- crafting
- repairing
- picking [_not working yet_]
- driving


###Thirst
When Drinks <= 0
- first 4 minutes do nothing, but Drinks slowly decreases (-0.1).
- next 6 minutes prerequisite to Thirst, Drinks decreases faster (-0.45).
- Thirst! Drinks decreases more faster (-0.75).

Thirst progressbar to 100% is filled with 30 minutes.
More than 20%: slows speed movement for -0.2. Drinks decreases more faster (-1.00).
After 40%: Drinks decreases very faster (-1.25).
More 60%: ...
When Thirst 80%: digestion is -0.5.