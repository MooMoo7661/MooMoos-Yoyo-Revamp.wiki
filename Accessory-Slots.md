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
