As with most other items, you should try and follow some conventions for your yoyos and yoyo accessories.

## AI Types
Ideally, you should only ever be using AI 99 for your yoyo projectiles, as this is what nearly any mod that does anything with yoyos would check.  
Without this crucial identifier, there really isn't a way to detect if a projectile is a yoyo or not.  
With all yoyo items, you should also by default just be adding them to vanilla's yoyo item set.
```csharp
        public override void SetStaticDefaults()
        {
           ItemID.Sets.Yoyo[Type] = true;
        }
```
This makes it easy to identify yoyo items and act accordingly.  
One such example of where this would be useful is in [TooltipModifiers.cs](https://github.com/MooMoo7661/MooMoos-Yoyo-Revamp/blob/master/Content/Global%20Classes/TooltipModifiers.cs#L31-L66).
```csharp
if (ItemID.Sets.Yoyo[item.type] || ContentSamples.ProjectilesByType[item.shoot].aiStyle == 99)
            {
                AddStatTooltips(item, ref tooltips);
                ...
```
As you can see, I generally try to check both `ItemID.Sets.Yoyo` and the AI type of the shot projectile.  
I do this because sometimes modders forget to include their items in vanilla's yoyo set.  