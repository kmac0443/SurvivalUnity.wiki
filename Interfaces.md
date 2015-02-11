###Interfaces

```C#
public class Storage
{
     // These variables are set by Unity
     public capacity;   
     public itemList;
     public currentItem;

     public void takeItem() {}
     public void removeItem() {}
     public void moveItem() {}
}

```
```C#
public class Inventory: Storage
{
     // These variables are set by Unity
     public void use() {}
     public void equip() {}
}

```

```C#
public class Item 
{
     // These variables are set by Unity
     public int MAX_DURABILITY;
     public int durability;   
     public int size;

     public void OnUse() {}
     public void decreaseDurability() {this.durability--;}
}

```

```C#
public class Person 
{
     // These variables are set by Unity
     public MAX_HEALTH;
     public currentHealth;
     public Inventory inventory;   

     public void onUpdate() {}
     public void onTime() {}
}

```

```C#
public class Player: Person
{
     // These variables are set by Unity
     public MAX_THIRST;
     public MAX_HUNGER;
     public MAX_STAMINA;
     public thirst;
     public hunger;
     public stamina;
     public toxicity;
     public PlayerClass myClass;
     
}

```

```C#
public class NPC: Person
{
     // These variables are set by Unity
     public list sayings;
}

```

```C#
public class PlayerAttributes 
{
     // These variables are set by Unity
     public constitution;
     public dexterity;
     public intelligence
     public strength;
}

```