Dummy skulls are skulls which don't render in the world. They are useful for when you need an `ItemStack` for setting an action wheel action's item or giving yourself the skull item.

While all skulls can be turned into an `ItemStack`, it is more convenient to create a skull yourself rather than relying on an event to give you one.

# Creating a dummy skull

You can create a dummy skull by running the `newSkull` function:

```lua
local skulls = require("FOXSkullAPI")

local dummySkull = skulls.newSkull("§fDummy Skull", "This is a dummy skull")
```

`require(<module: string>)` - The API is required and stored into a local variable `skulls`. This is how you access the API and you only ever need one require for each Lua script you write that needs to access FOXSkullAPI.

`skulls.newSkull(<name: string?>, <lore: string?>)` - A dummy skull was created by calling the `newSkull` function with two strings. The first string is the item's name and the second is the item's lore. Both of these support JSON strings and legacy formatting codes (§).

# Setting variables

A major reason you'd want a dummy skull is so you could get a skull with variables. Variables are stored in the skull's texture fields, and can be used to define the skull's unique behavior.

Go to the variables guide to learn about getting and setting variables on a skull.

# Getting the ItemStack

Now that you've successfully defined your skull, you're able to get your skull as an `ItemStack`. The `ItemStack` is used for setting an action wheel's action, creating an `ItemTask`, etc.

This example will show you how to create an action wheel action that gives you that skull as an item.

```lua
-- Create main page

local page = action_wheel:newPage()
action_wheel:setPage(page)

-- Give item function

local function giveDummySkull()
	-- Give skull in first available slot

	dummySkull:giveItem(64)

	-- Play item pickup sound

	sounds["minecraft:entity.item.pickup"]
		:pos(player:getPos())
		:volume(0.5)
		:pitch(2)
		:play()
end

-- Create action

page:newAction()
	:title("Dummy Skull x64")
	:item(dummySkull:getItemStack())
	:onLeftClick(giveDummySkull)
```

`dummySkull:giveItem(<count: integer?>, <damage: integer?>)` - `dummySkull` is given to the player as an item in the first available slot if they are in creative mode. It can take two integers, the first being the count or how many items should be given, and the second being the item's damage value.

`dummySkull:getItemStack()` - The `ItemStack` is returned from `dummySkull` and displayed as the action's item.

`function giveDummySkull() ... end` - A function is created by the user, and assigned to the action when it is left clicked by assigning `giveDummySkull`.