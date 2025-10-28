> [!IMPORTANT]
> This page is incomplete! Please keep this in mind when reading

Basic:

Explain how to set models that are captured by their part name in Blockbench

# Automatic Item Models

Skulls that follow the `Skull #Item Name` format are automatically applied when an item of that name appears in the world.

```
📄 model.bbmodel
├─ 📂 Skull #Plushie
│  ├─ 📂 Ears
│  │  ├─ 🟦 Left Ear
│  │  └─ 🟦 Right Ear
│  ├─ 🟦 Body
│  └─ ...
└─ 📂 Skull #Head
   ├─ 🟦 Head
   └─ 🟦 Head Layer
```

Skull names are case-insensitive and can appear anywhere in the name.

Including `#Plushie` in a ModelPart group’s name allows that part to apply to any skull with "plushie" found anywhere in the item’s name.


Intermediate:

Explain everything about how to set models, the model display contexts, item bakery extension, and give examples of setting models based on the name and variables

Advanced:

Explain name, lore, textures, and vars