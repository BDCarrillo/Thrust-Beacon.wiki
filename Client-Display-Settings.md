### Getting a more detailed log for your current grid:
Type "/beacon stats" and the server will send over detailed information on how the various aspects are contributing to the signal your grid is generating.  May take up to a second, given latency and time waiting for the next grid recalc.

### Accessing the menu:
Hit "Enter" to bring up the chat window, and then hit F2.  Click on "Mod Settings" in the top left.  These settings will persist across different worlds/save games.

| Control | Description |
| --- | --- |
| Select Friendly Signal Color | Click to bring up a color palette and select a color for friendly signals |
| Select Enemy Signal Color | Click to bring up a color palette and select a color for enemy signals |
| Select Neutral Signal Color | Click to bring up a color palette and select a color for neutral signals |
| Adjust Symbol Size | Click to bring up a sub menu with options to increase or decrease the symbol size |
| Adjust Label Text Size | Click to bring up a sub menu with options to increase or decrease the label text size |
| Adjust Broadcast Info Size | Click to bring up a sub menu with options to increase or decrease the text size of your own broadcast info |
| Move Broadcast Info Location | Click to bring up a sub menu with options to relocate your own broadcast info |
| - | - |
| Hide Signals within Xm | Click to change the distance to hide signals closer than the given value |
| Suppress signals if detected by WC | Click to cycle whether items detected by WeaponCore will have symbols drawn.  If using WC Radar, set this to true to eliminate overlaps.  Note that it may take a couple seconds to hand off between systems |
| Fade out after X seconds | Click to set how much time a signal should stay bright (IE you're received updates) and how slowly it should fade out.  A value of 10 would wait 10 seconds to start fading, and spend 10 seconds fading to black |
| Stop displaying after X seconds | Click to set how much time to display a signal after no more updates are received (IE last location is known, but no other updates are coming in) |
| Purge signal record after X minutes | Set how long to retain information after updates stop completely |
| - | - |
| Reset all settings | Does what it says on the tin |

As an example, if you want to keep the "last known" signal displayed solidly for longer, you would increase the Fade Out time up to the Stop displaying time.




