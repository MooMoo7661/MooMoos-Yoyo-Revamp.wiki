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
One thing you can do is just add your item to the proper bool set.  
