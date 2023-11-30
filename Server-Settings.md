Server settings are stored in the Storage folder of the world's save file.  Look for "ServerConfig.cfg"

* **IncludePowerInSignal** Default: true.  
If true, power output from batteries, engines, reactors, and solar will factor into the total signal emitted by a grid

* **DefaultPowerDivisor** Default: 600.  
The current output power of power producers is divided by this value to add to signal.  For example, a 12,000w output / 600 would add 20m of broadcast distance to the signal.

* **IncludeThrustInSignal** Default: true,

* **DefaultThrustDivisor** Default: 600, //Default thrust divisor if no other value is specified

* **LargeGridCooldownRate** Default: 0.95f, //Previous signal is multiplied by this per 59 tick cycle (unless freshly calc'd value is > than old value)

* **SmallGridCooldownRate** Default: 0.85f, //Same as above

* **ShutdownPowerOverMaxSignal** Default: true,

* **MaxSignalforPowerShutdown** Default: 500000,

* **ShutdownThrustersOverMaxSignal** Default: true,

* **MaxSignalforThrusterShutdown** Default: 500000,

* **IncludeWeaponHeatInSignal** Default: true,

* **DefaultWeaponHeatDivisor** Default: 1, //Explore further and find a good starting point for this value

* **SendSignalDataToSuits** Default: false //If false, characters outside of grids will not get beacon updates