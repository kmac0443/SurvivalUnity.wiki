###Interfaces

```C#
interface Unity
{
    void OnUpdate();
    void OnTime();
}
```

```C#
public class Person : Unity
{
    public Person()
    public AddItem()
    public RemoveItem()
    public DealDamage()
    public ReceiveDamage()
}
```

```C#
public class NPC : Person
{
    ...
}
```

```C#
public class Player : Person
{
    ...
}
```

```C#
public class StorageContainer
{
    public int MaxCapacity;
    public int Capacity;
    public List<Item> Items;
    public bool AddItem(Item item)
    public bool RemoveItem(Item item)
    public virtual string Info()
}
```

```C#
public class Inventory : StorageContainer
{
    ...
    public List<Item> Equipment;
    public bool EquipItem(Item item)
    public bool UnEquipItem(Item item)
    public int OutgoingDamage()
    public int DamageResistance()
    public override string Info()
}
```

```C#
public class Item 
{
    public Guid ID;
    public int Girth;   
    public string Label;
    public int Durability;
    public int Equip;
    public int Damage;
    public int Resistance;
    public string Info()
    public void OnUse()
}
```

```C#
public class AttributeManager
{
    public int Constitution;
    public int Strenght;
    public int Intelligence;
    public int Dexterity;
    public int OutgoingDamage();
    public int DamageResistance();
    public string Info();
}
```