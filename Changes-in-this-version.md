### Upcoming Changes in RasterPropMonitor v0.22.1

#### New Variables
* YAWNODE, PITCHNODE, YAWTARGET, PITCHTARGET now report the yaw and pitch angles between the front of the craft and the next maneuver node or the target.  If a node doesn't exist or there is no target, the variables report 0.

#### Fixes
* External plugins may successfully access RPM variables.  Pull request #338 courtesy GitHub user ndevenish.
* `HEATSHIELDTEMPERATUREFLUX` now works (it was named incorrectly in the code).  Issue #337.
* AoA and sideslip markers on the HUD now work correctly.  Issue #335.

#### Known Issues
* Some flavors of Linux 64-bit choke on a couple of the DDS images in this package. Issue #298.

### Upcoming Changes in RasterPropMonitor v0.23.0
* None yet

For prior changes, see [[Changes in previous versions]].
