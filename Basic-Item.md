# Basic Item
The basic item is a simple item that is not usable other than in crafting recipes. For example, diamonds, iron ingots, and other Minecraft material items.
When shown in the mod originally it has this texture: ![](https://github.com/TheWeirdSquid/Basic-Mod/blob/master/src/main/resources/assets/basicmod/textures/items/basic_item.png?raw=true)

## Contents
- [Technical Information](#Technical-Information)
- [Examples](#Examples)

## Technical Information
Class: `ItemBase`

Constructor:
```java
ItemBase(String name, CreativeTabs tab)
```

Parameters:
- `name`: A `String` object that specifies the internal name of the item.
- `tab`: A `CreativeTabs` object that specifies the tab of the creative inventory that the item will be placed in.

## Examples
1. To create a ruby item that will go in the Materials tab of the creative inventory:
```java
public static final ItemBase RUBY = new ItemBase("ruby", CreativeTabs.MATERIALS);
```
2. To create an obsidian ingot item that will go in the Decorations tab of the creative inventory (because why not):
```java
public static final ItemBase OBSIDIAN_INGOT = new ItemBase("obsidian_ingot", CreativeTabs.DECORATIONS);
```