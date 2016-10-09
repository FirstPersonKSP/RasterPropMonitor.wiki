### Changes in RasterPropMonitor v0.27.1
For KSP 1.1.3 - RPM Build #19157

RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available. None of these mods are required - they simply provide additional IVA control or information options. Versions indicate the version of the mod that RPM was tested against.  ~~Strikethrough~~ indicates versions previously known to work which may not work now.

* Chatterer v0.9.90
* Docking Port Alignment Indicator v6.4
* Ferram Aerospace Research v0.15.6.1
* Kerbal Alarm Clock v3.7.1
* MechJeb v2.5.8
* Pilot Assistant v1.12.5
* RealChute v1.4.1.1

#### Fixes
* `RADARALTVERTSPEED` no longer gets stuck reporting NaN or Infinity.  Issue #575.
* JSISetInternalCameraFOV now correctly re-hides Kerbals when exiting / entering IVA.  Issue #582.

#### New Features
* JSIVariableAnimator has an experimental mode that may reduce overhead, although some props (generally some types of blinking lights) will behave differently.  This mode may be enabled by editing rpm-config.cfg and adding `UseNewVariableAnimator = true` to the config file.  Feedback on this change would be appreciated.  Issue #564.
* CUSTOM_ variables can test inputs for being NaN or Inf.  Issue #580.
* `TARGETSAMESOI` returns 1 if the current target is in the same SoI as the vessel, or 0 if it is not, or if there is no target.  Issue #588.
* Courtesy linuxgurugamer, two newer Hullcam models now work with RPM's ExtCam feature.  Issue #589.

#### Known Issues
* Running KSP with -force-glcore causes RPM shaders to fail to load, resulting in pink blocks instead of text (along with other visual artifacts).  Issue #521.
* Nav waypoint markers no longer appear on the PFD navball.  Issue #539.

### Upcoming Changes in RasterPropMonitor v0.28.0
For KSP 1.2 - RPM Build #xxxxx

RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available. None of these mods are required - they simply provide additional IVA control or information options. Versions indicate the version of the mod that RPM was tested against.  ~~Strikethrough~~ indicates versions previously known to work which may not work now.

* ~~Chatterer v0.9.90~~
* ~~Docking Port Alignment Indicator v6.4~~
* ~~Ferram Aerospace Research v0.15.6.1~~
* ~~Kerbal Alarm Clock v3.7.1~~
* ~~MechJeb v2.5.8~~
* ~~Pilot Assistant v1.12.5~~
* ~~RealChute v1.4.1.1~~

####BREAKING CHANGE
* **ATTENTION IVA MAKERS**: Due to KSP's change from TextMesh to TextMeshPro, the color tags (eg `[#00ff00]` *must* be changed to an HTML-style format `<color=#00ff00>`).

####FIXES
* RPM works with -force-glcore.  Issue #521.
* Compatible with KSP 1.2.  Issue #592.

For prior changes, see [[Changes in previous versions]].
