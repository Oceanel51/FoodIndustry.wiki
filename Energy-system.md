### "Energy consumption system"
Energy consumption depends on player activity:

- walking - **1.5 + armor durability and slots**
- mining - **1.6**
- driving - **0.4**
- shooting [_not working yet_]
- picking - **1.4 + armor durability and slots**
- repairing - **1.6 + armor durability and slots**
- crafting - **1.5 + crafting queue counts * 0.02** [_will be finalized_]


### "Overeating"
Max value is 80%, which to 0% decreases in 2 minutes.

If **overeating** > 0 then "**fat**" increases by "overeating% * Player activity"


### "Fat"
When Player init value equal to -78.

Values can be **from 0 to 1000**. When Player **starving**, fat can fall to **-100**!

All **excess of Energy** appends to fat, only reducing them **10 times**.

All **excess of Drinks** appends to fat, only reducing them **20 times**.