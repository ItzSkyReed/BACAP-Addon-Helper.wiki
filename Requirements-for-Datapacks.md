Since Bacap Addon Helper is designed primarily for [Enhanced Discoveries (ED)](https://modrinth.com/datapack/bacap-enhanced-discoveries), a significant number of elements within the addon must be structured in the same way as in BACAP and ED to ensure proper functionality. A list of these elements is provided below.


## 1. Tiers
BACAP Addon Helper supports only standard tiers:

| Tier               | Advancement Description Color (color in advancement menu) and Title color in msg function | Possible Frames (Task, Goal, Challenge)     | Technical Name     | Message Translation Key in msg function                                                         | Description color in msg function | Possible tabs (folder names) |
|--------------------|-------------------------------------------------------------------------------------------|---------------------------------------------|--------------------|-------------------------------------------------------------------------------------------------|-----------------------------------|------------------------------|
| Task               | green / #55FF55                                                                           | Task                                        | task               | %1$s has made the advancement %2$s%3$s%4$s                                                      | #49DB49                           | Any                          |
| Goal               | #75E1FF                                                                                   | Goal                                        | goal               | %1$s has reached the goal %2$s%3$s%4$s                                                          | #63BDD7                           | Any                          |
| Challenge          | dark_purple / #AA00AA                                                                     | Challenge                                   | challenge          | %1$s has completed the challenge %2$s%3$s%4$s                                                   | #C900C7                           | Any                          |
| Super Challenge    | #FF2A2A                                                                                   | Challenge                                   | super_challenge    | %1$s has completed the super challenge %2$s%3$s%4$s                                             | #DC2727                           | challenges                   |
| Root               | #CCCCCC                                                                                   | Task                                        | root               | No message                                                                                      | No color                          | Any                          |
| Milestone          | yellow / #FFFF55                                                                          | Challenge                                   | milestone          | %1$s has completed every advancement in the %2$s tab, earning them the advancement %3$s%4$s%5$s | #E5E74F                           | bacap                        |
| Advancement Legend | gold / #FFAA00                                                                            | Challenge                                   | advancement_legend | %1$s has completed every advancement in the %2$s tab, earning them the advancement %3$s%4$s%5$s | gold / #FFAA00                    | bacap                        |
| Hidden             | light_purple / #FF55FF                                                                    | Technically any, but challenge 99% of times | hidden             | %1$s has found the hidden advancement %2$s%3$s%4$s                                              | #DE4ADC                           | Any                          |

## 2. Tabs
BACAP Addon Helper supports only standard 16 tabs (roots):
| Folder name | Display Name     |
|-------------|------------------|
| adventure   | Adventure        |
| animal      | Animals          |
| bacap       | B&C Advancements |
| biomes      | Biomes           |
| building    | Building         |
| challenges  | Super Challenges |
| enchanting  | Enchanting       |
| end         | The End          |
| farming     | Farming          |
| mining      | Mining           |
| monsters    | Monsters         |
| nether      | Nether           |
| potion      | Potions          |
| redstone    | Redstone         |
| statistics  | Statistics       |
| weaponry    | Weaponry         |
