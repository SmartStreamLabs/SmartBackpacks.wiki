Smart Backpacks works with:

This backpack mod works with these mods/systems:

- `Curios`: for a back slot / curios slot so the backpack can be worn.
- `JEI`: for recipe viewing. This is not deep gameplay integration, but recipes and crafting info work with it.
- `Create`: mainly through fluid interaction. The `Fluid Storage Upgrade` and `Fluid Transfer Upgrade` are designed to work with pipes, tanks, and Create-style fluid setups.
- `mods with pipes / item transport`: through the `Hopper Upgrade`, `Filter Upgrade`, and inventory/fluid handling, it works with automation that can insert or extract items and fluids.
- `mods with FE energy systems`: through the `Capacitor Upgrade`, as long as the mod uses standard `FE` / energy storage.
- `mods with custom fluids`: through the `Fluid Storage Upgrade`, as long as those fluids use normal Minecraft/NeoForge fluid handling.
- `mods with storage blocks`: such as `chests`, `barrels`, and other containers that behave like normal inventories.
- `mods with tools / wrenches`: through the `Auto Tool Swap Upgrade`, as long as those tools are regular items in the backpack and their block/tool behavior can be detected.

Short version:
- `Curios` = yes, real compatibility
- `JEI` = yes, for recipes
- `Create` = partial/directly useful, especially for fluids and automation-style setups
- `other pipe / storage / FE / fluid mods` = usually yes, if they use standard item, fluid, or energy systems

What this usually means:
- it does not always need special hardcoded compatibility for each individual mod
- it often works automatically with mods that use standard inventory, fluid, and FE handlers

If you want, I can also turn this into a cleaner mod-page section like:
- `Supported Integrations`
- `Works With`
- `Compatible With Most Mods Using Standard Item / Fluid / FE Systems`

![alt](https://media.forgecdn.net/attachments/1636/180/create-mod-png.png)

