Protocolize supports the usage of inventories. With protocolize, you can create your own custom GUIs or even manipulate other inventories without changing the server side contents.

# Creating an inventory
Creating a custom inventory is pretty straight forward. Just construct a new instance of `de.exceptionflug.protocolize.inventory.Inventory` and you are good to go.
```java
Inventory inventory = new Inventory(InventoryType.GENERIC_9X4, TextComponent.fromLegacyText("§9Inventory"));
```
This will create a chest inventory with 4 rows. Feel free to check out other `InventoryType`s as well!

# Setting items

Protocolize comes with it's own ItemStack class. You can set those ItemStacks by simply calling the `setItem` method of `Inventory`.
```java
inventory.setItem(0, new ItemStack(ItemType.GLASS_PANE));
```
This will set a glass pane into the first slot of the inventory.

# Showing an inventory
After you have set some items into your inventory, it is time to show a player your work. Simply call `InventoryModule.sendInventory(player, inventory);` and your custom GUI opens up for that specified player.

# Events
You have the possibility to listen for several events.

## InventoryClickEvent
Like on bukkit, you can catch clicks on items in your inventory. Just construct a normal BungeeCord event listener.
```java
public class ClickListener implements Listener {  
  
  public void onClick(InventoryClickEvent event) {  
    if(event.getClickType() == ClickType.RIGHT_CLICK) {  
      ItemStack itemStack = event.getClickedItem();  
      if(itemStack != null) {  
        event.getPlayer().sendMessage("You have clicked "+itemStack.getType().name());  
      } else {  
        event.getPlayer().sendMessage("You have clicked nothing.");  
      }
    }
  }  
  
}
```
You also can listen for `InventoryOpenEvent`s and `InventoryCloseEvent`s.

## PlayerInteractEvent

You can also listen for player interactions.
```java
public class InteractListener implements Listener {  
  
  public void onClick(PlayerInteractEvent event) {  
    if(event.getCurrentItem().getType() == ItemType.BLAZE_ROD) {  
      event.getPlayer().sendMessage("You have clicked your blaze rod.");  
    }
  }
   
}
```

## Manipulating the player inventory

When you need to change contents of the player inventory, you can do this by obtaining the players Inventory using
```java
PlayerInventory inventory = InventoryManager.getInventory(player.getUniqueId());
```
Now you can set custom items using the `setItem` method.
```java
inventory.setItem(40, new ItemStack(ItemType.BLAZE_ROD));
```
Please note that you will have to use the minecraft slot index numbers. **Not the bukkit converted ones**. Click [here](https://wiki.vg/File:Inventory-slots.png) for the minecraft slot index numbers.

After changing the contents of the player inventory, it is neccessary to call `inventory.update();`.
