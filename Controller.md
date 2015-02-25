#Controller API

##Data Controllers
These controllers receive calls from Unity (clicks, keys, etc) and react by making necessary changes to the Model.  Together, these classes should contain access to all Models.

####Data Management Controller

```C#
class DataManagementController
{
    CharacterController character;
    TimeController time;
}
```

####Scene Model Controller
 Handles character collision with scene borders (changing scenes or outer boundaries).

```C#
class SceneModelController
{
    SceneModel model;

    // Unity will send the scene to the controller so appropriate scene information can
    //   can be loaded into the model
    void ChangeScene(Scene);
}
```

####Character Controller
Handles character Model changes including inventory and meters

```C#
class CharacterController
{
    CharacterModel model;

    // Passes these actions on to model
    void OnHour();
    void TakeDamage();
    double getDamage();
    
    void UseItem(); // tells InventoryController to use an item
    bool HasOnHand(Item); // checks for a specific Item in hand
}
```

####Time Controller
Handles changes in time and has a list of ITimeAffected Controllers to call every hour

```C#
class TimeManagementController
{
    // These include Character Controller
    List<ITimeAffected> listeners; 
    
    // This value will change depending as the character moves or acts
    double time;  

    // value when the above variable "time" incurs the OnHour function 
    double const TIME_PER_HOUR;
    
    // Calls OnHour() for all listeners
    void OnHour();
    void AddTime(double);
}
```

####Interaction Controller
Handles 'E' key press calls by checking area (colliders) for Interactable Environments (storage, trees, water, etc).

```C#
class InteractionController
{    
    // Checks for colliders in Transform area to interact with
    void OnEKeyPressed();
}
```

####NPC Controller
Handles interaction between character and NPCs

####Inventory Controller
Handles interaction between character and NPCs

```C#
class InteractionContoller
{
    // This dictionary will allow specific actions (ex: open the confirmation box for chopping down trees
    //   or opening a storage container in a house) 
    Dictionary <Collider, IAction> reactions;
    
    // This model will hold the current model showing and the item selected
    InventoryModel model;

    // These will handle checking for where the mouse is clicked on the inventory gui
    MousePressed()
    MouseReleased()
    
}
```

```C#
class GUIFrameController
{
    // This dictionary will allow specific actions based on which button on the GUI is pressed 
    Dictionary <string, IAction> reactions;    
    
   // Handles button action
   ButtonPressed(string);
}
```

##View Controllers
These controllers listen for changes in the Model and react by informing Unity of necessary changes to the View.

![](https://www.lucidchart.com/publicSegments/view/54eb8ebb-f828-4f28-ae4f-38a80a00804f/image.png)

####Character Movement Controller
Handles changes to character position

####NPC Movement Controller
Handles npc movement when not interacting with character

####Meter View Controller
Shows changes to the meters from the Model in Unity

####Inventory View Controller
Handles opening/closing inventory gui.