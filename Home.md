**FOXSkullAPI** is a Figura API designed to let anyone create and interact with player skulls, regardless of experience.

It aims to make skull modeling, rendering, and behavior control simple while remaining compatible with all Minecraft versions supported by Figura.

You can view the compatibility chart [here](resources/Issues)

# Features

FOXSkullAPI offers a variety of features, including but not limited to:

* **BlockBench Integration**<br>
  Automatically apply models to skulls based on item names.<br>
* **Indexable Skulls**<br>
  Skulls can be indexed by their position as a vector, their ItemStack, or BlockState.<br>
  Each skull also has a UUID that can be used for indexing.
* **Mutable Skulls**<br>
  Each skull has its own class defining its model, functions, and behavior.
* **Skull Events**<br>
  Events are fired whenever a skull is initialized or deinitialized, providing access to the mutable skull.
* **Skull Models**<br>
  A model can be set for each initialized skull, with an optional context.<br>
  The API handles rendering and model swapping automatically.
* **Skull Variables**<br>
  Skulls can have custom variables stored in their texture data.
* **NBT Parsing**<br>
  Access data from skull NBT without worrying about version differences.
* **Error Handling**<br>
  Errors in skull events or functions affect only the skull, not the entire avatar.<br>
  Errored skulls display a hover tooltip showing the traceback.
* **Skull Outlines**<br>
  Skulls have custom outlines when errored or hovered over, visible even through blocks.<br>
  To see hover outlines on non-errored skulls, you must hold a skull with the same owner.