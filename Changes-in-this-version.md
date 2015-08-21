### RasterPropMonitor v0.22.1

For KSP 1.0.4.

#### Supported Mod Versions
RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available.  None of these mods are required - they simply provide additional IVA control or information options.  Versions indicate the version of the mod that RPM was tested against.

* [Docking Port Alignment Indicator](http://forum.kerbalspaceprogram.com/threads/43901) v6.2
* [Ferram Aerospace Research](http://forum.kerbalspaceprogram.com/threads/20451) v0.15.4.1
* [MechJeb](http://forum.kerbalspaceprogram.com/threads/124336) v2.5.3
* [RealChute](http://forum.kerbalspaceprogram.com/threads/57988) v1.3.2.3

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
