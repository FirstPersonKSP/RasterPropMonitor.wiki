### RasterPropMonitor v0.23.2
For KSP 1.0.4

RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available. None of these mods are required - they simply provide additional IVA control or information options. Versions indicate the version of the mod that RPM was tested against.
* Docking Port Alignment Indicator v6.2
* Ferram Aerospace Research v0.15.5.1
* MechJeb v2.5.3
* RealChute v1.3.2.3

#### Fixes
* Text rendering colors in OpenGL matches (closely enough) colors in DirectX.  Issue #318.
* JSIHUD ladder depth has been nudged slightly so vertical / horizontal bars are above it, instead of coplanar with it.  Issue #328.
* JSIRadar's ability to automatically target a docking port is now functional.  Issue #409.
* The MechJeb RPM page works again.  Issue #410.
* MechJeb Ascent Autopilot works with MJ dev builds 514 and later.  Issue #413.

### Upcoming Changes in RasterPropMonitor v0.24.0
For KSP 1.0.5

RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available. None of these mods are required - they simply provide additional IVA control or information options. Versions indicate the version of the mod that RPM was tested against.
* Docking Port Alignment Indicator v6.2
* Ferram Aerospace Research v0.15.5.2
* MechJeb v2.5.3 dev build 520
* RealChute v1.3.2.4

#### Fixes
* KSP 1.0.5 compatibility
* Fix MechJeb SetSmartass method so it works again. Issue #417.

#### New Features
* JSIMechJeb.SetLaunchInclination and .GetLaunchInclination can be used to control launch inclination.
* JSIParachute.ParachutesSafeState now works with RealChute (requires RealChute 1.3.2.4).  Issue #296.
* JSIParachute.ParachuteSafetyValue returns 1 if all parachutes may be deployed safely, 0 is some of them may be, and -1 if none of them may safely deploy.

#### New Variables
* The SYSR_ suffix `DEPLETED` returns 1 when a craft or stage has capacity for a resource, but the resource is effectively depleted (< 0.01 units).
* `IASPEED` returns indicated air speed in m/s.

#### Miscellany
* TIMETONEXTAPSIS returns 0 instead of NaN when the orbit is invalid.
* ATMOSPHEREDEPTH uses the stock value (same as the atmosphere gauge) when it is available.  Issue #426.
* Updated to MM 2.6.13 (included).

#### Known Issues
* The new Mk1 cockpit does not have an RPM IVA.  I don't have time to work on one soon, so if someone wants to share their IVA, I'll be happy to incorporate it.  Issue #428.

For prior changes, see [[Changes in previous versions]].
