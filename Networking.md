The networking module handles packet registration and sending. It also provides a standardised StreamCodec that can be used across Forge 1.20.1 and NeoForge 1.21.1+.

***

## Creating Your First Packet

Packets are created through implementing `NetworkPacket<P>` where `P` is the name of the packet class. This interface provides the function `exec()` which is where you can put your payload.

### NeoForge 1.21.1 Packet Example
```java
public record MyPacket(int number) implements NetworkPacket<MyPacket> {

    //NeoForge 1.21.1 requires a TYPE field and overload
    public static final Type<MyPacket> TYPE = new Type<>(
            new ResourceId("my_mod_id", "my_packet").mc() //Using ResourceId for easier porting
    );

    @Override public Type<? extends CustomPacketPayload> type() { return TYPE; }

    //---

    //NeoForge 1.21.1+: Use RegistryFriendlyByteBuf
    public static final StreamCodec<RegistryFriendlyByteBuf, MyPacket> STREAM_CODEC =
            StreamCodecBuilder.<RegistryFriendlyByteBuf, MyPacket>create()
                    .add(CommonCodecs.INT, MyPacket::number)
                    .build(values -> new MyPacket((Integer) values.get(0)));

    @Override
    public void exec(IPayloadContext context) { //IPayloadContext for NeoForge. Network.Context for Forge
        System.out.println("MyPacket was received!");
    }
}
```

### Forge 1.20.1 Packet Example
```java
public record MyPacket(int number) implements NetworkPacket<MyPacket> {
    //Type is not required here, as it does not extend CustomPacketPayload - the rest is similar

    //Forge 1.20.1: Use FriendlyByteBuf
    public static final StreamCodec<FriendlyByteBuf, MyPacket> STREAM_CODEC =
            StreamCodecBuilder.<FriendlyByteBuf, MyPacket>create()
                    .add(CommonCodecs.INT, MyPacket::number)
                    .build(values -> new MyPacket((Integer) values.get(0)));

    @Override
    public void exec(NetworkContext.Context context) { //Different context class, similar usage
        System.out.println("MyPacket was received!");
    }
}
```


## Registering Your First Packet

Packets are registered during the `NetworkRegisterEvent`

```java
public MyMod(IEventBus modEventBus, ModContainer modContainer) {
        modEventBus.addListener(MyMod::registerPacket);
    }

public static void registerPacket(NetworkRegisterEvent event) {
        //For NeoForge 1.21.1+ - Must also specify the side the packet can be received on.
        event.register(Networking.Side.CLIENT, SyncClientDatapackPacket.TYPE, SyncClientDatapackPacket.STREAM_CODEC);

        //For Forge 1.20.1
        event.register(MyPacket.class, MyPacket.STREAM_CODEC);
    }
```

## Sending Your First Packet

Packet distribution is handled by the main `Networking` class.

```java
//Same method call on all versions
Networking.sendToClient(serverPlayer, new MyPacket(22));
Networking.sendToServer(new MyPacket(22));
```

## StreamCodec

If you don't already know about Codecs/StreamCodecs, they are essentially ways of encoding and decoding data. 

StreamCodecs do this over the network. Really simply: they break down the packet into primitive types like integers and strings so they can be sent - this is **ENCODING**. When the packet is received on the other side, it has to be rebuilt - or **DECODING**- from the primitive types into something usable, like a packet object.

One of the big advantages of AlfinoLib is the standardised StreamCodec. As Forge 1.20.1 does not have native StreamCodecs, porting this can be a pain. Using this library, StreamCodecs are exactly the same on all versions.

> Note: Where you see ByteBuf...
>
> Forge 1.20.1 requires `FriendlyByteBuf`
>
> NeoForge 1.21.1 requires `RegistryFriendlyByteBuf`

There are a few ways to make a StreamCodec

* `new StreamCodec<ByteBuf, Object>() {...}`  - Define encode/decode functions directly _(simplest and easiest in my opinion, shown in example below)_
* `StreamCodec.of(encode, decode)` - Define encode/decode from elsewhere
* `StreamCodecBuilder<ByteBuf, Object>.create().add(...).build()` - Similar usage to the vanilla `composite`, but more limited.

```java
public static final StreamCodec<RegistryFriendlyByteBuf, MyPacket> STREAM_CODEC = new StreamCodec<RegistryFriendlyByteBuf, MyPacket>() {
        @Override 
        public void encode(RegistryFriendlyByteBuf buf, MyPacket packet) {
            buf.writeInt(packet.number); //Write the int from the packet to be sent across the network
        }

        @Override
        public MyPacket decode(RegistryFriendlyByteBuf buf) {
            return new MyPacket(buf.readInt()); //Read the int from the network to turn back into a packet
        }
    };
```