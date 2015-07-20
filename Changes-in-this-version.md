### RasterPropMonitor v0.21.1

For KSP 1.0.4.

#### Supported Mod Versions
RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available.  None of these mods are required - they simply provide additional IVA control or information options.  Versions indicate the version of the mod that RPM was tested against.

* [Docking Port Alignment Indicator](http://forum.kerbalspaceprogram.com/threads/43901) v6.2
* [Ferram Aerospace Research](http://forum.kerbalspaceprogram.com/threads/20451) v0.15.3.1
* [MechJeb](http://forum.kerbalspaceprogram.com/threads/124336) v2.5.3
* [RealChute](http://forum.kerbalspaceprogram.com/threads/57988) v1.3.2.3

#### Fixes
* Various bugs related to MechJebRPM and JSIFAR have been fixed.  Issue #293.
* The JSI external camera now can be found in the basicScience tech node instead of scienceTech.  Thanks to forum user Yemo for pointing out the tech tree change.

#### New Features
* The ability to query spoiler state and flap position from FAR, along with the ability to toggle spoilers and adjust flaps.  At the present, this requires building a dev version of FAR (it is unsupported in the latest released version of FAR).  Issue #280.

#### Miscellany
* A couple of minor tweaks were done to text rendering.

#### Known Issues
* The HUD ladder draws outside its bounds (drawing on the vertical strips / heading strip) when rolled.  Issue #272.
* The 64 bit version of KSP in Linux chokes on two of the DDS textures in this package.  Issue #298.

### Upcoming Changes in RasterPropMonitor v0.21.2

* [Ferram Aerospace Research](http://forum.kerbalspaceprogram.com/threads/20451) v0.15.4

#### Fixes
* Assorted Null Reference Exceptions (including Issue #307).
* Props sometimes don't start until you click something (Issue #308).
* The HUD ladder no longer draws outside of its bounds (Issue #272).
* The HUD now correctly says kPa instead of Pa for dynamic pressure.

#### New Features
* JSIActionGroupSwitch now includes an optional config field `refreshRate` like many other prop configs.

For prior changes, see [[Changes in previous versions]].
