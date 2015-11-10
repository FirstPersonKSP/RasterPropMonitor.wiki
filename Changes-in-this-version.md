### RasterPropMonitor v0.23.2
For KSP 1.0.4

#### Fixes
* Text rendering colors in OpenGL matches (closely enough) colors in DirectX.  Issue #318.
* JSIHUD ladder depth has been nudged slightly so vertical / horizontal bars are above it, instead of coplanar with it.  Issue #328.
* JSIRadar's ability to automatically target a docking port is now functional.  Issue #409.
* The MechJeb RPM page works again.  Issue #410.
* MechJeb Ascent Autopilot works with MJ dev builds 514 and later.  Issue #413.

### Upcoming Changes in RasterPropMonitor v0.24.0
For KSP 1.0.5

#### Fixes
* KSP 1.0.5 compatibility
* Fix MechJeb SetSmartass method so it works again. Issue #417.

#### New Features
* JSIMechJeb.SetLaunchInclination and .GetLaunchInclination can be used to control launch inclination.

#### Miscellany
* TIMETONEXTAPSIS returns 0 instead of NaN when the orbit is invalid.
* ATMOSPHEREDEPTH uses the stock value (same as the atmosphere gauge) when it is available.  Issue #426.

#### Known Issues
* The new Mk1 cockpit does not have an RPM IVA.  I don't have time to work on one soon, so if someone wants to share their IVA, I'll be happy to incorporate it.  Issue #428.

For prior changes, see [[Changes in previous versions]].
