### Location:
Server settings are stored in the Storage folder of the world's save file.  Look for "ServerConfig.cfg"

***
### Fields:
| Setting | Default | Description |
| --- | --- | --- |
| IncludePowerInSignal | true | If true, the current power output from batteries, engines, reactors, and solar will factor into the total signal emitted by a grid |
| DefaultPowerDivisor | 600 | The current output power of power producers is divided by this value to add to signal.  For example, a 12,000w output / 600 would add 20m of broadcast distance to the signal.  Note that you can customize this value per-block via the signal producers config |
| IncludeThrustInSignal | true | If true, the current thrust output of all thrusters on the grid will factor into the total signal emitted by a grid |
| DefaultThrustDivisor | 600 | The current output thrust of thrusters is divided by this value to add to signal.  Note that you can customize this value per-block via the signal producers config |
| LargeGridCooldownRate | 0.95f | This defines how quickly signal degrades (when the output is less than the current signal) for large grids.  The signal is multiplied by this value every second |
| SmallGridCooldownRate | 0.85f | Same as above, but for small grids.  Effectively this makes them cool down at 3x the rate at 15%, instead of 5% for large grids|
| ShutdownPowerOverMaxSignal | true | If true, power will be forcibly shut down if the total signal exceeds the max signal value below.  Once it cools below the max signal value, power can be turned back on |
| MaxSignalforPowerShutdown | 500000 | Max signal value for power shutdown option above, in meters |
| ShutdownThrustersOverMaxSignal | true | If true, thrusters will be forcibly shut down if the total signal exceeds the max signal value below.  Once it cools below the max signal value, thrusters can be turned back on |
| MaxSignalforThrusterShutdown | 500000 | Max signal value for thruster shutdown option above, in meters |
| IncludeWeaponHeatInSignal | true | If true, the current heat output of all weapons on the grid will factor into the total signal emitted by a grid |
| DefaultWeaponHeatDivisor | 1 | If weapon heat is included, the current heat output of each weapon will be divided by this value and then added to the total signal |
| SendSignalDataToSuits | false | If false, characters not seated in grids will not get beacon updates