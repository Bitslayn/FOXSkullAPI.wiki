FOXSkullAPI has many features which push the capabilities of Figura and Minecraft. This table shows all the issues, which ones were fixed (in 0.1.6), and what issues still exist. Please note that this table includes issues that may or may not be fixable from within FOXSkullAPI itself.

**DO NOT HARASS PALADIN ABOUT THESE ISSUES!!!** They will be fixed when they are fixed! This only exists so that you know they are in the process of being fixed.
# Issues
This is not a complete list of issues, and only includes the issues I've discovered. If I'm lucky enough, all skull related issues will be fixed by the time 0.1.6 is released, or they're small enough to patch in SkullAPI itself.

| Issue                                                     | Reason                                                                                                                     |                    Resolution                    |  Affects Versions  |                             Fixed                             |
| --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------: | :----------------: | :-----------------------------------------------------------: |
| ItemBakery error when baking items                        | RenderTasks cannot be copied when a ModelPart is copied                                                                    | Set `disableCache` to true in FOXItemBakery.lua  |  1.16.5 - 1.21.8   |  0.1.6 [gh#400](https://github.com/FiguraMC/Figura/pull/400)  |
| Erroring skull items don't have a tooltip                 | Skulls which have been dropped or placed in item frames aren't given an entity                                             |                        -                         |  1.16.5 - 1.21.8   | Pending [gh#441](https://github.com/FiguraMC/Figura/pull/441) |
| Same skull model applied for skulls held in both hands    | Skulls are given the ItemStack of the left hand for both hands, only in third person                                       |                        -                         | 1.21+ (Unverified) |                           Not fixed                           |
| Baked items appear a different light level, red, or white | RenderTasks take the light level, damage tint, or creeper overlay of the last player who set those properties to any group |                        -                         |  1.16.5 - 1.21.8   |  0.1.6 [gh#433](https://github.com/FiguraMC/Figura/pull/433)  |
| Baked items appear flat on the ground                     | Skulls don't have a GROUND render context                                                                                  |                        -                         |  1.16.5 - 1.21.8   |  0.1.6 [gh#441](https://github.com/FiguraMC/Figura/pull/441)  |
| Missing skull outlines when hovering                      | `vectors.toCameraSpace()` returns an incorrect y value                                                                     |             Patch applied by default             | 1.21+ (Unverified) |                           Not fixed                           |
| Skull outlines move when the player moves                 | View bobbing causes issues with outline matrices                                                                           | Disable view bobbing in Options > Video Settings | 1.21+ (Unverified) |                           Not fixed                           |
# Compatibility Chart
This API has functions which access the skull's NBT (components on 1.20.5 and above)
This chart shows which NBT is accessed by skulls, and what versions they can be accessed from.

|              |     Blocks      |      Items      |
| :----------: | :-------------: | :-------------: |
|   **Name**   |      1.21+      | 1.16.5 - 1.21.8 |
|   **Lore**   |        -        | 1.16.5 - 1.21.8 |
| **Textures** | 1.16.5 - 1.21.8 | 1.16.5 - 1.21.8 |
