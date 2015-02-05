###Interfaces

```C#
public class Inventory{
     // These variables are set by Unity
     public capacity;   
     public itemList;
     public currentItem;

     public void takeItem() {}
     public void removeItem() {}
     public void use() {}
     public void equip() {}
     public void move() {}
}

```

```C#
public class Item {
     // These variables are set by Unity
     public int MAX_DURABILITY;
     public int durability;   
     public int size;

     public void OnUse() {}
     public void decreaseDurability() {this.durability--;}
}

```

```C#
public class Person {
     // These variables are set by Unity
     public MAX_HEALTH;
     public currentHealth;
     public Inventory inventory;   

     public void onUpdate() {}
     public void onTime() {}
}

```

```C#
public class Player: Person{
     // These variables are set by Unity
     public MAX_THIRST;
     public MAX_HUNGER;
     public MAX_STAMINA;
     public thirst;
     public hunger;
     public stamina;
     public toxicity;
     
}

```

```C#
public class NPC: Person{
     // These variables are set by Unity
     public list sayings;
}

```