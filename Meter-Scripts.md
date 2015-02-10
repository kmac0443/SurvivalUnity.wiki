```C#
public class IMeter
{
     // These variables are set by Unity
     public max;

     public void onHour();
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
     public void change(int amount);
     public void onChange(); // handles the change in damage overall
     public int getDamageFor(string damageType);
     public void change(int amount, string damageType);
}

```

```C#
public class StaminaMeter
{
     // These variables are set by Unity
     public int current;

     public void onHour();
     public void change(int amount); // exhaustion when current <= 0
}

```

```C#
public class FoodMeter
{
     // These variables are set by Unity
     public int current;
     public const int TIME_DEGRADE;

     public void onHour();
     public void change(int amount); // if amount reaches zero, character.destroy() 
}

```

```C#
public class WaterMeter
{
     // These variables are set by Unity
     public int current;
     public const int TIME_DEGRADE;

     public void onHour();
     public void change(int amount); // if amount reaches zero, character.destroy() 
}

```
