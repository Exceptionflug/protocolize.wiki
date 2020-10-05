Sending packets is pretty straight forward. Just call the `sendPacket` method of `Connection.Unsafe`. An instance of Unsafe is obtainable from `ProxiedPlayer`s and `Server`s.

Sending a packet to a client (for example a `CloseWindow` packet):
```java
player.unsafe().sendPacket(new CloseWindow(id));
```

Sending a packet to a server (for example a `HeldItemChange` packet):
```java
server.unsafe().sendPacket(new HeldItemChange(slot));
```
