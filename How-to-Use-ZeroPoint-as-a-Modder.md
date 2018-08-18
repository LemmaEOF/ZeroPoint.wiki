ZeroPoint (ZP) is an energy system for Rift. It's similar to RF or Forge Energy, but focused on being a more enjoyable experience for users. This document will describe how to use ZP in your mods to to keep the game fun and engaging.

## Importing
At the moment, there is no specific maven for ZeroPoint. You can  To add ZeroPoint to your project, you can use jitpack, Curse maven, or add the API jar to your libs folder.

## Player Interface
Since mods are meant to be played with, making sure the player interface is easy to understand is crucial. Fundamentally, ZP measures rates in power per *second* instead of power per tick, because it's much easier to get a feel for how long a second is than how long a tick is. All code-side interactions will still be per-tick, but any player-facing information should be power per second.

Almost all power systems have a distinct color, and ZeroPoint is no exception. I've designed ZP bar gui elements that you are free to use in your ZP-based project. For anything else that shows ZP, the color should be `#005A5A` or other colors appearing in the ZP bar.

[Full ZP bar texture](http://bbkr.space/assets/zeropoint/zp_bar_full.png) | [Empty ZP bar texture](http://bbkr.space/assets/zeropoint/zp_bar_empty.png)

## Balancing
ZeroPoint is based off of Forge Energy and Redstone Flux, so is usable for many of the same cases. However, it isn't affected by the power creep that's impacted RF for a long while. It's best for the players to keep it that way, so here are a few guidelines to keep things in balance.

- No (powerful) passive power generation.

While passive power gen can be convenient and helpful, it doesn't lead to a good experience for the player. Passive power generation is what's known as a First Order Optimal strategy, meaning that it's seen as the best way to go, even when it's not very efficient. This can lead to a lot of server impact with people just spamming weak but passive power gen instead of creating more powerful systems that take more effort. Vazkii had an [experience with this](https://vazkii.us/#blog/sins-of-a-solar-empire) in his time developing Botania, and decided to remove passive power gen to improve his mod.

Many tech mods have issues with this, especially ones like Environmental Tech and Draconic Evolution. Their systems are expensive, but they generate so much power that you never need to worry about it again. It just doesn't feel fun to grind to a payoff of having no more work to do.

- Furnace fuels generate at most 10 ZP per fuel tick.

This doesn't mean that all solid-fueled generators can only generate at 200 ZP/s. This means that for any item where `TileEntityFurnace.isItemFuel(item)` returns true, the generator will generate a total of 10 ZP times the `TileEntityFurnace.getBurnTimes()` for that item, as fast or as slow as you'd like. No matter the generator, if it runs *exclusively* off solid fuel, it should generate exactly 16,000 ZP for a piece of coal.

This might not seem like a lot of power, but that's exactly the point. As I mentioned, ticks aren't a good time unit for player understanding. It makes everything seem so much smaller than it really is. Use the 200 ZP/s figure instead of the 10 ZP/t figure, and it suddenly becomes a lot more clear how much power is being made.

- No single block, machine, non-configurable multiblock, or item can hold more than 10,000,000 ZP, and nothing can produce or consume more than 200,000 ZP/s.

As mentioned earlier, Forge went through a massive power creep because of mods trying to be OP by requiring huge amounts of power. I want to avoid that, since power creep just increases grinding and doesn't make anything more fun or engaging, no matter how ridiculous the powers you get in return are. While it makes perfect sense for freeform multiblocks (like EnderIO capacitor banks) to connect to each other and share a collective energy storage, strict-structure "multiblocks" like a Draconic Evolution orb are much closer to a single big block than an actual multiblock made out of many components. While there are multiple tiers of Draconic Evolution orb, no two orbs of the same tier are any different, so structures like that don't count as a multiblock.

- ZP is not magic. Don't use it (alone) for magic.

While magic mods are very cool and fun to play with, ZP is not designed for magic mods. Unless it makes sense in your mod (for example, it's explicitly a magitech mod or the magical item has technological components), do not use ZP to power it. Specifically, ZP should not be used to power creative flight or death-cheating (lava invincibility, total damage shielding, hunger-filling, etc), unless there is some clear reason why ZP is the thing that's necessary to power it.

These are some pretty aggressive restrictions, but remember that they are first and foremost guidelines. I can't force you to follow them, and it may turn out that doing things differently might lead to a better mod. I will, however, recommend that you follow them, because a stable, cohesive mod ecosystem leads to better experience for everyone. 

## Further Reading
Beyond the Vazkii article I linked earlier, I'd recommend you watch Extra Credits' [video](https://www.youtube.com/watch?v=EitZRLt2G3w) on first order optimization, and general primers on engaging game design are helpful as well. Minecraft is still a game, and making it a fun one is the first priority.