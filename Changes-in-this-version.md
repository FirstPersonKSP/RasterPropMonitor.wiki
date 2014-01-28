### RasterPropMonitor v0.15-dev

#### Bugs fixed

* TARGETDISTANCEZ would be negative if the target was in front of the ship and positive if it was behind. The sign on that was flipped to get it to make more sense.

#### New features

* The needsElectricCharge option in JSIActionGroupSwitch is now applicable to all actions.
* A new option in handler configuration now lets you write background and page handlers which are aware of each other.
* JSIOrbitDisplay now makes better decisions on what to display, making it more useful.
* JSIOrbitDisplay will now draw the orbits and positions of all celestial bodies orbiting the body that the vessel is orbiting (for instance, the Mun and Minmus when the ship orbits Kerbin).

For prior changes, see [[Changes in previous versions]].