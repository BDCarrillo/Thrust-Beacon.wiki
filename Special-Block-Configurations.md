### Location:
Special Block Configurations are stored in the Storage folder of the world's save file. Look for "BlockConfig.cfg"

***
### Overview:
Special block configurations serve to alter the signal output OR detection capability of the grid they are on.  They can have multiple attributes (noted below) attached to a subtype ID, meaning you can assign these values to vanilla or modded blocks.

***
### Fields:

| Name | Type | Description |
| --- | --- | --- |
| subTypeID | Text | Block subtypeID.  Can be a passive or functional block.  Functional blocks will be checked if enabled for any bonuses/effects |
| SignalCooldown | Float | Additive to cooldown multipliers, a value of -0.05f would make a grid cooldown faster or 0.01f would make a grid cool down slower |
| SignalRange | Int | Meters- Positive to make the grid this block is on detectable further, or negative to decrease the distance it can be detected |
| DetectionRange | Int | Meters- Positive to make detection of other grids possible at higher distances |
| DetailRange | Float | % modifier to range to show details on signals.  >0 will make details visible further away if data masking is enabled.  This is additive to the server-level DataMaskingRange |


***
### Samples:
The sample below is written automatically when first loading the mod, with the following descriptions:

**heatsinkExample**  This would emulate a passive heat sink, which improves the cooldown rate but does add a fixed 1km to signal as the thermal emission/reflective surface would be more easily detected

**detectionAntenna**  This would emulate a passive antenna that adds 5KM to the range to detect other grids, but the risk of bouncing signals back increases the range to detect this grid by 2.5KM

**stealthDrive**  This would emulate an actively powered internal heatsink (aka Mass Effect Normandy), decreasing detection range by 10km but at the cost of slower cooldown, degraded range of your sensors by 2.5km, and high energy cost to have active (idle vs active energy set via SBC on a functional block type)

**iffModule**  This emulates finer sensors to determine more detailed information on a contact, such as the faction tag and hostility, at the cost of being slightly more detectable by 5 km.  The 0.10f example value would make details on contacts visible from 10% further away.

```            
<?xml version="1.0" encoding="utf-16"?>
<BlockConfigDict xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <cfg>
    <dictionary>
      <item>
        <Key>heatsinkExample</Key>
        <Value>
          <subTypeID>heatsinkExample</subTypeID>
          <SignalCooldown>-0.02</SignalCooldown>
          <SignalRange>1000</SignalRange>
        </Value>
      </item>
      <item>
        <Key>detectionAntenna</Key>
        <Value>
          <subTypeID>detectionAntenna</subTypeID>
          <SignalRange>2500</SignalRange>
          <DetectionRange>5000</DetectionRange>
        </Value>
      </item>
      <item>
        <Key>stealthDrive</Key>
        <Value>
          <subTypeID>stealthDrive</subTypeID>
          <SignalCooldown>0.01</SignalCooldown>
          <SignalRange>-10000</SignalRange>
          <DetectionRange>-2500</DetectionRange>
        </Value>
      </item>
    </dictionary>
  </cfg>
</BlockConfigDict>
```

