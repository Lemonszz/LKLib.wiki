Registry Utilities can generally be found in `party.lemons.lklib.util.registry`


### RegistryHelper
This utility allows you to easily register all fields of a specific type in a class.

**Simple Usage**

All objects you wish to register need to be `static` and `final`
```java
   public class ModItems
   {
      public static final Item IRON_SPEAR = new SpearItem();
      public static final Item BEAR_TRAP = new TrapItem();

      public static void init()
      {
         RegistryHelper.register("mymodid", Registry.ITEM, Item.class, ModItems.class);
      }
   }
```
Call `ModItems.init()` from your ModInitalizer. The call to RegistryHelper does not need to be in the same class as the fields.
