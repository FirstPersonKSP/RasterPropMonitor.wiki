### RasterPropMonitor v0.22.0

For KSP 1.0.4.

#### Supported Mod Versions
RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available.  None of these mods are required - they simply provide additional IVA control or information options.  Versions indicate the version of the mod that RPM was tested against.

* [Docking Port Alignment Indicator](http://forum.kerbalspaceprogram.com/threads/43901) v6.2
* [Ferram Aerospace Research](http://forum.kerbalspaceprogram.com/threads/20451) v0.15.4.1
* [MechJeb](http://forum.kerbalspaceprogram.com/threads/124336) v2.5.3
* [RealChute](http://forum.kerbalspaceprogram.com/threads/57988) v1.3.2.3

#### Fixes
* Switching from JSITransparentPod-enabled craft to JSINonTransparentPod craft no longer leaves IVA visible under some circumstances.  Courtesy forum user JPLRepo.
* The JSIHeadsUpDisplay optional camera has been restored.  Issue #320.

#### New Features
* JSIInternalRPMButtons now has `ButtonPrecisionMode` and `ButtonPrecisionModeState` to allow props to switch precision control mode on and off.  Issue #306.
* HUD vertical bars can now be configured with `enablingVariable` and `enablingVariableRange` to control when the vertical bar is visible.  Issue #311.
* TARGETALTITUDE now reports the altitude of celestial bodies when the active vessel is not orbiting the body.  Issue #305.
* JSIParachute now has ParachuteSafeState, which reports true if all parachutes may safely deploy (**NOTE:** this feature is limited to stock parachutes at this time; RealChute parachutes require changes to RealChute).  Issue #296.
* Computations and updates have been moved to a VesselModule.  This may help performance on complex spacecraft where multiple RPM-enabled IVAs are present.  Issue #282.
* NAND and NOR operations now work for Custom Variables.  Issue #327.
* JSISASMenu now has a `menuTitleFormatString` for customizing the menu display.  Issue #326.
* The HUD ladder and heading bar may use custom textures for the prograde markers.  Issue #322.
* Generators and Resource Converters that generate electricity may be controlled via JSIInternalRPMButtons:ButtonEnableElectricGenerator (and queried with ButtonEnableElectricGeneratorState).  Issue #332.

#### New Variables
* PRECISIONCONTROL returns 1 when the inputs are configured for precision control (the KSP UI shows blue arrows), and 0 when precision control is off (default orange arrows).  Issue #306.
* PITCHPROGRADE, PITCHRETROGRADE, ..., YAWPROGRADE, YAWRETROGRADE, ... new variables provide the pitch and yaw angles for all six cardinal orbital directions relative to the craft's nose.  Issue #269.

#### Miscellany
* RasterPropMonitor now includes ModuleManager 2.6.7.
* Other (major) internal tweaks / refactoring.

#### Known Issues
* Some flavors of Linux 64-bit choke on a couple of the DDS images in this package.  Issue #298.
* AoA and sideslip markers on the HUD are inaccurate when banking.  Issue #335.

### Upcoming Changes in RasterPropMonitor v0.22.1

#### New Variables
* YAWNODE, PITCHNODE, YAWTARGET, PITCHTARGET now report the yaw and pitch angles between the front of the craft and the next maneuver node or the target.  If a node doesn't exist or there is no target, the variables report 0.

#### Fixes
* External plugins may successfully access RPM variables.  Pull request #338 courtesy GitHub user ndevenish.
* `HEATSHIELDTEMPERATUREFLUX` now works (it was named incorrectly in the code).  Issue #337.
* AoA and sideslip markers on the HUD now work correctly.  Issue #335.

For prior changes, see [[Changes in previous versions]].
