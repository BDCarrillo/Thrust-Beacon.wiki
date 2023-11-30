### Overview
This mod seeks to break from the beacon-block based systems for broadcasting ship locations with a new UI look and more server-level options.  The intent is to loosely mimic detectability by sensors inherent to each grid, modified by specialty blocks.  Depending on settings, the signal output of a grid can be based on the current thrust, current power, and/or weapon heat.

The server monitors each grid, recalculating their signal output each second, and sends a minimal amount of data to each client in range of a grid for them to draw the symbology.  This eliminates the common disparity between client and server settings found in beacon based scripts, as servers cannot directly set beacon ranges.

***
### Client display settings:

[Client Display Settings](https://github.com/BDCarrillo/Thrust-Beacon/wiki/Client-Display-Settings)

***
### Servers have three areas to customize:

[Server Settings](https://github.com/BDCarrillo/Thrust-Beacon/wiki/Server-Settings)

[Signal Producers](https://github.com/BDCarrillo/Thrust-Beacon/wiki/Signal-Producer-Configurations)

[Special Blocks](https://github.com/BDCarrillo/Thrust-Beacon/wiki/Special-Block-Configurations)

***
### Credits:
VengantMjolnir for the original idea to break from the beacons and mimic WC Radar rendering, code research, and their iconography

Final977 for a few modifier ideas

Synirr for the Nexus integration and general support

Drew720 and \<\<danimal\>\> for bouncing ideas

