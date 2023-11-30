Server settings are stored in the Storage folder of the world's save file.  Look for "ServerConfig.cfg"

* **IncludePowerInSignal ** = true,
* **DefaultPowerDivisor ** = 600, //Default power divisor if no other value is specified
* **IncludeThrustInSignal **= true,
* DefaultThrustDivisor = 600, //Default thrust divisor if no other value is specified
* LargeGridCooldownRate = 0.95f, //Previous signal is multiplied by this per 59 tick cycle (unless freshly calc'd value is > than old value)
* SmallGridCooldownRate = 0.85f, //Same as above
* ShutdownPowerOverMaxSignal = true,
* MaxSignalforPowerShutdown = 500000,
* ShutdownThrustersOverMaxSignal = true,
* MaxSignalforThrusterShutdown = 500000,
* IncludeWeaponHeatInSignal = true,
* DefaultWeaponHeatDivisor = 1, //Explore further and find a good starting point for this value
* SendSignalDataToSuits = false //If false, characters outside of grids will not get beacon updates