```C#
public class IMeter
{
     // These variables are set by Unity
     public max;

     // can be onHalfHour, etc 
     // abstract function for handling time change
     public void onHour();

     // general function for changing meter value
     public void change(int amount);
}

```

```C#
public class HealthMeter
{
     // These variables are set by Unity
     Dictionary<string, int> damage;
     // Types: 
     //   Ash
     //   HP
     //   Food
     //   Water

     public void onHour();

     // changes HP value in damage dictionary
     public void change(int amount);

     // handles the change damage effect (to the meter)
     public void onChange();

     // uses string for damage type to get value
     public int getDamageFor(string damageType);

     // uses string for specific change,
     public void change(int amount, string damageType);
}

```

```C#
public class StaminaMeter
{
     // These variables are set by Unity
     public int current;
     public int TIME_DEGRADE;

     public void onHour();

     // exhaustion when current <= 0
     public void change(int amount);
}

```

```C#
public class FoodMeter
{
     // These variables are set by Unity
     public int current;
     public const int TIME_DEGRADE;

     public void onHour();

     // if current reaches 0, character.destroy()
     public void change(int amount);
}

```

```C#
public class WaterMeter
{
     // These variables are set by Unity
     public int current;
     public const int TIME_DEGRADE;

     public void onHour();

     // if current reaches zero, character.destroy() 
     public void change(int amount);
}

```
