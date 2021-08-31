Hello there,

you find yourself here because you have interest in migrating your existing plugin to Protocolize 2. Great news. In the following, I will show you which methods have changed.

# General changes

## Dependencies
You only need one maven dependency from now on. You can completely remove all other protocolize dependencies from your project. Just add:
```xml
<dependency>
  <groupId>dev.simplix</groupId>  
  <artifactId>protocolize-api</artifactId>  
  <version>2.0.0</version>
  <scope>provided</scope>
</dependency>
```

The repository hasn't changed though.

## Namespace
The namespace was changed from `de.exceptionflug.protocolize` to `dev.simplix.protocolize`. This means you have to fix your imports in your project.

## Naming conventions
The naming scheme for accessors and mutators have been changed in favor of a more fluent looking api. All `get` and `set` prefixes for accessors and mutators have been removed and the methods are now returning `this`. Example:

```java
// old
inventory.setTitle("Hello");
inventory.setItem(0, itemStack);

// new
inventory.title("Hello").item(0, itemStack);
```

# ProtocolAPI

The `ProtocolAPI` class has been completely restructured and is now the central platform independent component registry of Protocolize. It's name has changed to `Protocolize` and offers access to the providers.

## PacketRegistration

The `PacketRegistration` class has been changed in the favor of platform independence to an interface called `ProtocolRegistrationProvider`. The instance can be accessed using `Protocolize#protocolRegistration`.

## EventManager

The `EventManager` class has been changed in the favor of platform independence to an interface called `PacketListenerProvider`. The instance can be accessed using `Protocolize#listenerProvider`.

## TrafficManager

All traffic related features have been completely removed from Protocolize. There is no replacement for that.

# Packet listeners
Now I will go into detail about what has changed in packet listening.

## PacketAdapter
The api for listening to packets has been reworked. There is no `PacketAdapter<T>` class anymore. Just use `AbstractPacketListener<T>` from now on.

## PacketReceiveEvent / PacketSendEvent

The event classes have been completely rewritten to be platform independent. The `player` method (formerly `getPlayer`) is now returning an instance of `ProtocolizePlayer`. If you want to get the platform dependend player from it, just call `ProtocolizePlayer#handle`.
The `server` method (formerly `getServer`) is still returning the platform dependent `ServerInfo` but it's return type depends now on a generic `S`.

When manipulating received packets, calling `markForRewrite` is only necessary on BungeeCord. Though it is recommended to also call the method on Velocity for compatibility reasons.

### Register a listener

The registration has been changed due to the `ProtocolizeAPI` changes:
```java
// old
ProtocolAPI.getEventManager().registerListener(new MyListener());

//new
Protocolize.listenerProvider().registerListener(new MyListener());
```

# InventoryModule / WorldModule

There are no static module classes anymore. Their functionality has been moved into the new `ProtocolizePlayer` class. Opening or closing inventories and playing sounds are now handled by that api. To get an instance of `ProtocolizePlayer` you have to access the `ProtocolizePlayerProvider`.
```java
ProtocolizePlayer player = Protocolize.playerProvider().player(uniqueId);
```

# Events

Due to the lack of an platform independent event api, there are no events anymore.

## InventoryClickEvent

In order to listen to inventory clicks, you have to register a `Consumer<InventoryClick>` by using the `Inventory#onClick` method.

## InventoryCloseEvent

In order to listen to an inventory close, you have to register a `Consumer<InventoryClose>` by using the `Inventory#onClose` method.

## InventoryOpenEvent

This event has been completely removed. There is no simple replacement for that but you can register an `AbstractPacketListener<OpenWindow>` to listen for opened windows. You can obtain the `Inventory` instance by using the `windowId`:
```java
Inventory inventory = event.player().registeredInventories().get(event.packet().windowId());
```

## PlayerInteractEvent

You can register a `Consumer<PlayerInteract>` using `ProtocolizePlayer#onInteract`. This will register the interact consumer **only** for that specific player. If you wish to register interact consumers for all player, consider using something like this during enable:
```java
Protocolize.playerProvider().onConstruct(player -> {
    player.onInteract(interact -> {
        // handle interact
    });
});
```
This will automatically execute your interact consumer registration when a ProtocolizePlayer has been constructed.
