### Location:
Server settings are stored in the Storage folder of the world's save file.  Look for "ServerConfig.cfg"

***
### Fields:
| Setting | Default | Description |
| --- | --- | --- |
| IncludePowerInSignal | true | If true, the current power output from batteries, engines, reactors, and solar will factor into the total signal emitted by a grid |
| DefaultPowerDivisor | 120000 (int) | The current output power of power producers is divided by this value to add to signal.  For example, a 300 MW LG Large Reactor output / 120000 would add 2.5KM of broadcast distance to the total signal.  Note that you can customize this value per-block via the signal producers config |
| IncludeThrustInSignal | true | If true, the current thrust output of all thrusters on the grid will factor into the total signal emitted by a grid |
| DefaultThrustDivisor | 600 (int) | The current output thrust of thrusters in newtons is divided by this value to add to signal.  For example, a LG Large Ion puts out 4.3MN of thrust / 600 would add a bit over 7KM to the total signal output.  Note that you can customize this value per-block via the signal producers config |
| LargeGridCooldownRate | 0.95f (float) | This defines how quickly signal degrades (when the output is less than the current signal) for large grids.  The signal is multiplied by this value every second |
| SmallGridCooldownRate | 0.85f (float) | Same as above, but for small grids.  Effectively this makes them cool down at 3x the rate at 15%, instead of 5% for large grids|
| ShutdownPowerOverMaxSignal | true | If true, power will be forcibly shut down if the total signal exceeds the max signal value below.  Once it cools below the max signal value, power can be turned back on |
| MaxSignalforPowerShutdown | 500,000 (int) | Max signal value for power shutdown option above, in meters |
| ShutdownThrustersOverMaxSignal | true | If true, thrusters will be forcibly shut down if the total signal exceeds the max signal value below.  Once it cools below the max signal value, thrusters can be turned back on |
| MaxSignalforThrusterShutdown | 500,000 (int) | Max signal value for thruster shutdown option above, in meters |
| IncludeWeaponHeatInSignal | true | If true, the current heat output of all weapons on the grid will factor into the total signal emitted by a grid |
| DefaultWeaponHeatDivisor | 1 (int) | If weapon heat is included, the current heat output of each weapon will be divided by this value and then added to the total signal |
| SendSignalDataToSuits | false | If false, characters not seated in grids will not get beacon updates
| IncludeShieldHPInSignal | true | If true, Defense Shields current shield health will be factored into the total signal output |
| DefaultShieldHPDivisor | 50 (int) | Amount to divide Defense Shields HP by to add to signal.  With the default value of 50, every 1 million shield HP would add 20km to the signal output. |
| Distance1 | 2500 (int) | Broadcast distance max for the first label/symbol category |
| Distance2 | 100,000 (int) | Broadcast distance max for the second label/symbol category |
| Distance3 | 200,000 (int) | Broadcast distance max for the third label/symbol category |
| Distance4 | 300,000 (int) | Broadcast distance max for the fourth label/symbol category |
| Distance5 | 400,000 (int) | Broadcast distance max for the fifth label/symbol category.  Note anything exceeding this will be the sixth label/symbol category |
| Label1 | "Idle Sig" | Text label for first label/symbol category |
| Label2 | "Small Sig" | Text label for second label/symbol category |
| Label3 | "Medium Sig" | Text label for third label/symbol category |
| Label4 | "Large Sig" | Text label for fourth label/symbol category |
| Label5 | "Huge Sig" | Text label for fifth label/symbol category |
| Label6 | "Massive Sig" | Text label for sixth label/symbol category |
| LabelShutdown | "OVERHEAT - SHUTDOWN" | Text label for anything that is "overheated" or otherwise "shut down" |
| UpdateBeaconOnControlledGrid | false | If true, each client in control of a grid will post signal updates to one beacon within the controlled grid group.  Beacons tagged for updates will have [PRI] amended to their name.  Only recommended if NPCs are present that will react to beacon signals |
| SuppressShutdownForNPCs | false | If true, NPC factions won't be subject to shutdown for signals going over maximum.  NPC factions are defined as those that don't accept humans (factions SBC option) or those that do not contain any humans |
| SuppressSignalForNPCs | false | If true, NPC owned grids won't contribute to signals (generates a zero signal).  NPC factions are defined the same as above. |
| EnableDataMasking | false | If true, grids above the DataMaskingRange will appear as neutral/unknown |
| DataMaskingRange | 0.75f | Percent of signal range above which to mask data, and below which to reveal data.  For example a SPRT grid outputting a signal of 100km would appear as an unknown from 75-100km, but SPRT below 75km.  Can be additively modified by blocks using the DetailRange field.  Does not apply to grids in your faction |
| CombineRange | 5000 | Meters, if signals are within this distance of eachother and beyond the combine beyond minimum, they will be combined.  0 disables combining. |
| CombineBeyond | 75000 | Meters, signals inside this distance will never be combined.  0 disables combining. |
| CombineIncrementSize | true | If enabled, each combined grid will bump up the signal size to the next bracket |
| CombineIncludeQuantity | false | If enabled, the quantity of combined signals will be shown, ie "5x ABC.Signal" |
| EnablePlanetOcclusion | true | If enabled, planets in LOS of a signal will block them |
| EnableBroadcastMirroringForNPCs | false | If enabled, NPC grids will have a signal output (SuppressSignalForNPCs must be false) that mirrors their antenna or beacon range at minimum.  IE if their mod calculated signal output is 10km, but they have an antenna set to 15km, 15km will be used. |
| EnableBroadcastMirroring | false | If enabled, player grids will have a signal output that mirrors their antenna or beacon range at minimum (see description above) |
| IncludeMassInSignal | false| If true, the mass of a non-static grid will factor into the signal generation |
| DefaultMassDivisor | 20 (int) | The current mass of the non-static grid is divided by this value to add to signal.  For example a 10,000kg grid would produce a 500m signal with the default value. |