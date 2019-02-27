The `ItemBase` class is a basic item that is not right-clickable, and has no special properties.

## Constructor
```java
public ItemBase(String name, CreativeTabs tab) {}
```
### Parameters
- `name`: A `String` that represents the internal name of the item.
- `tab`: A `CreativeTabs` object that specifies the tab that the item will be in in the creative inventory.

## Examples
1. To create a ruby item that will go in the Materials tab of the creative inventory:
```java
public static final ItemBase RUBY = new ItemBase("ruby", CreativeTabs.MATERIALS);
```
2. To create an obsidian ingot item that will go in the Decorations tab of the creative inventory (because why not):
```java
public static final ItemBase OBSIDIAN_INGOT = new ItemBase("obsidian_ingot", CreativeTabs.DECORATIONS);
```