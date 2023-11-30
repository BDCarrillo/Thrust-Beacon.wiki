Server settings are stored in the Storage folder of the world's save file.  Look for "ServerConfig.cfg"

* **IncludePowerInSignal** Default: true

If true, the current power output from batteries, engines, reactors, and solar will factor into the total signal emitted by a grid


* **DefaultPowerDivisor** Default: 600 

The current output power of power producers is divided by this value to add to signal.  For example, a 12,000w output / 600 would add 20m of broadcast distance to the signal.  Note that you can customize this value per-block via the signal producers config

* **IncludeThrustInSignal** Default: true

If true, the current thrust output of all thrusters on the grid will factor into the total signal emitted by a grid

* **DefaultThrustDivisor** Default: 600

The current output thrust of thrusters is divided by this value to add to signal.  Note that you can customize this value per-block via the signal producers config

* **LargeGridCooldownRate** Default: 0.95f, //Previous signal is multiplied by this per 59 tick cycle (unless freshly calc'd value is > than old value)

* **SmallGridCooldownRate** Default: 0.85f, //Same as above

* **ShutdownPowerOverMaxSignal** Default: true

If true, power will be forcibly shut down if the total signal exceeds the max signal value below.  Once it cools below the max signal value, power can be turned back on

* **MaxSignalforPowerShutdown** Default: 500000

Max signal value for power shutdown option above, in meters

* **ShutdownThrustersOverMaxSignal** Default: true

If true, thrusters will be forcibly shut down if the total signal exceeds the max signal value below.  Once it cools below the max signal value, thrusters can be turned back on

* **MaxSignalforThrusterShutdown** Default: 500000

Max signal value for thruster shutdown option above, in meters

* **IncludeWeaponHeatInSignal** Default: true

If true, the current heat output of all weapons on the grid will factor into the total signal emitted by a grid

* **DefaultWeaponHeatDivisor** Default: 1

If weapon heat is include

* **SendSignalDataToSuits** Default: false //If false, characters outside of grids will not get beacon updates

| Setting | Default | Description |
| --- | --- | --- |

| IncludePowerInSignal | true | If true, the current power output from batteries, engines, reactors, and solar will factor into the total signal emitted by a grid |