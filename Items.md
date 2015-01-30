The user will be able to find or make tools (depending on knowledge level). Tools will degrade on use.

Random Psuedo-Code (I'm not even sure if unity works this way):
```C#
public class Item {
     // These variables are set by Unity
     public int MAX_DURABILITY;
     public int durability;     

     public void OnUse() {}

     public void decreaseDurability() {this.durability--;}
}

```
#Minimal Items
| Items | Acquisition | Attack Rank |
|---|---|---|---|---|
| Cloth Filter         | Rip clothes  | N/A | 
| Fishing Pole         | Stick + String + Knife | N/A | 
| Berry/Medicine Pouch | Clothes + String | N/A |  
| Mouth Filter         | Cloth Filter + String | N/A |  
| Canteen              |   | N/A |  
| Sticks               | Scavenge from Forest | N/A |
| Logs                 | Scavenge from Forest with Hatchet | 5 |
| Hatchet              |   | 2 |  
| Shovel               |   | 3 |  
| Pickax               |   | 2 | 
| Knife                |   | 1 |  

#Additional Features
* Bow and Arrow
* Rifle
* Sword
* Hammer
* Bullets
* Animal Traps