FOXSkullAPI has many features which push the capabilities of Figura and Minecraft. This table shows all the issues, which ones were fixed (in 0.1.6), and what issues still exist. Please note that this table includes issues that may or may not be fixable from within FOXSkullAPI itself.

**DO NOT HARASS PALADIN ABOUT THESE ISSUES!!!** They will be fixed when they are fixed! This only exists so that you know they are in the process of being fixed.
# Issues

| Issue                                                                                     | Reason                                                                                                                                                                   | Resolution                                      |                             Fixed                             |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------- | :-----------------------------------------------------------: |
| ItemBakery error when baking items                                                        | RenderTasks cannot be copied when a ModelPart is copied                                                                                                                  | Set `disableCache` to true in FOXItemBakery.lua |  0.1.6 [gh#400](https://github.com/FiguraMC/Figura/pull/400)  |
| Erroring skull items don't have a tooltip                                                 | Skulls which have been dropped or placed in item frames aren't given an entity                                                                                           | Unfixable, wait for a Figura update             | Pending [gh#441](https://github.com/FiguraMC/Figura/pull/441) |
| Holding a skull in both hands causes both to take the same model on 1.21                  | Skulls are given the ItemStack of the left hand for both hands, only in third person                                                                                     | Unfixable, wait for a Figura update             |                           Not fixed                           |
| Baked items appear a different light level, red, or white                                 | RenderTasks take the light level, damage tint, or creeper overlay of the last player who set those properties to any group                                               | Unfixable, wait for 0.1.6                       |  0.1.6 [gh#433](https://github.com/FiguraMC/Figura/pull/433)  |
| Baked items appear flat when dropped on the floor                                         | Skulls don't have a GROUND render context                                                                                                                                | Unfixable, wait for 0.1.6                       |  0.1.6 [gh#441](https://github.com/FiguraMC/Figura/pull/441)  |
| Looking at a skull while holding one doesn't outline placed skulls close to the crosshair | Depending on the cause, if you aren't holding a skull of the same owner then this is intentional. In 1.21, the methods used to detect if a skull is looked at is flipped | Issue already patched                           |                           Not fixed                           |
# Compatibility Chart
This API has functions which access the skull's NBT (components on 1.20.5 and above)
This chart shows which NBT is accessed by skulls, and what versions they can be accessed from.

|              |     Blocks      |      Items      |
| :----------: | :-------------: | :-------------: |
|   **Name**   |      1.21+      | 1.16.5 - 1.21.8 |
|   **Lore**   |        -        | 1.16.5 - 1.21.8 |
| **Textures** | 1.16.5 - 1.21.8 | 1.16.5 - 1.21.8 |
