###Interfaces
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
public class Inventory{
     // These variables are set by Unity
     public capacity;   

     public void takeItem() {}
     public void removeItem() {}
}

```