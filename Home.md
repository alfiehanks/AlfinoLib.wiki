Minecraft Forge and NeoForge can be frustrating to maintain across multiple versions, especially when the API, packet registration, codecs, and datapack systems constantly change between ports.

## What is this library for?
AlfinoLib is designed to simplify that process by providing a stable abstraction layer with consistent method names and shared APIs across Forge 1.20.1, NeoForge 1.21.1, and NeoForge 26.1. Instead of repeatedly rewriting networking code, adapting datapack handling, or fixing broken method names between loaders and versions, porting can focus on the actual gameplay and implementation differences that matter.

**These docs are currently a work in progress.** More updates to the library are due to be added, with plans for a GUI container module, as well as other things.

Currently, AlfinoLib:
* Provides standardised StreamCodecs between Forge 1.20.1, NeoForge 1.21.1 and NeoForge 26.1
* Provides a Network module that keeps your packet classes similar between all versions
* Provides a datapack API that syncs between client and server - perfect for custom data, like costs
* Provides stable method calls: for example, `ResourceId` to stop `ResourceLocation` and `Identifier` breaking between ports

## Recommendation

If you are using AlfinoLib primarily for cross-version porting, it is recommended to begin development on the highest supported version - currently NeoForge 26.1 - and then port downward.

The largest differences exist between Minecraft Forge and NeoForge. Since AlfinoLib is primarily designed around NeoForge, developing on the latest version first will give you cleaner code and a smoother porting process. Porting downward to Forge generally requires less boilerplate and fewer compatibility adjustments than attempting to port upward later.
