1.21.11 saw the change of [`ResourceLocation` to `Identifier`](https://docs.neoforged.net/primer/docs/1.21.11/neo/) in NeoForge.If you're supporting versions pre and post this change, like me, you may be familiar with the pain of replacing these.

I present to you - not a `ResourceLocation`, not an `Identifier` but a combination of both - a `ResourceId`!

## How to use ResourceId

`ResourceId` ensures a stable call to ResourceLocations/Identifiers that will not break between ports and will just automatically work.

```java
    //Create a ResourceId with the modid and path
    public ResourceId myId = new ResourceId("modid", "path");

    //Create from string
    ResourceId id = ResourceId.parse("modid:path")

    //Converts the ResourceId to the correct ResourceLocation/Identifier depending on your version
    myId.mc()
```