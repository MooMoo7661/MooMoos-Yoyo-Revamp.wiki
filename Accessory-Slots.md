## Enabling/Disabling the Yoyo Accessory Slots

[YoyoModPlayer.cs](https://github.com/MooMoo7661/MooMoos-Yoyo-Revamp/blob/master/Content/ModPlayers/YoyoModPlayer.cs#L17-L24) provides some fields for manually enabling/disabling the yoyo bag slots.  
```csharp
        public bool stringSlot = false;
        public bool gloveSlot = false;
        public bool supportGloveSlot = false;
        public bool counterweightSlot = false;
        public bool drillSlot = false;
        public bool ringSlot1 = false;
        public bool ringSlot2 = false;
        public bool trickSlot = false;
```
It should be obvious which one to use, so just set one of those to true in your accessory `UpdateAccessory` method.  

## Making your Accessories Work
You may notice that you can't put your accessories in the yoyo bag slots, since they check either of 2 things to be true.  
### Using Bool Sets
One thing you can do is just add your item to the proper bool set.  
[ItemSets.cs](https://github.com/MooMoo7661/MooMoos-Yoyo-Revamp/blob/master/Content/Utility/ItemSets.cs) provides many bool sets to simply just add items to.  
For example, to add your custom yoyo glove to the proper bool set, you would do this in your item: 
```csharp
        public override void SetDefaults()
        {
            //... other item stuff
            CombinationsMod.Content.Utility.ItemSets.YoyoGlove[Type] = true;
        }
```
### Using Mod_X types
The mod also provides classes to inherit from, simply just for less code usage when dealing with the options to load/unload items in the config.  
[ItemLoader.cs](https://github.com/MooMoo7661/MooMoos-Yoyo-Revamp/blob/master/Content/ItemLoader.cs) has the following `Mod_X` types:  
* ModDrill
* ModRing
* ModString
* ModYoyo  

The only real reason you'd inherit from any of these is to have that easy loading/unloading options associated with the config, but otherwise I strongly recommend to just use the bool sets.