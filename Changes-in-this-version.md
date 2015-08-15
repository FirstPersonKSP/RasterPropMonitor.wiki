### RasterPropMonitor v0.21.2

For KSP 1.0.4.

#### Supported Mod Versions
RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available.  None of these mods are required - they simply provide additional IVA control or information options.  Versions indicate the version of the mod that RPM was tested against.

* [Docking Port Alignment Indicator](http://forum.kerbalspaceprogram.com/threads/43901) v6.2
* [Ferram Aerospace Research](http://forum.kerbalspaceprogram.com/threads/20451) v0.15.4
* [MechJeb](http://forum.kerbalspaceprogram.com/threads/124336) v2.5.3
* [RealChute](http://forum.kerbalspaceprogram.com/threads/57988) v1.3.2.3

#### Fixes
* Assorted Null Reference Exceptions (including Issue #307).
* Props sometimes don't start until you click something (Issue #308).
* The HUD ladder no longer draws outside of its bounds (Issue #272).
* The HUD now correctly says kPa instead of Pa for dynamic pressure.

#### New Features
* JSIActionGroupSwitch now includes an optional config field `refreshRate` like many other prop configs.
* The ability to query spoiler state and flap position from FAR, along with the ability to toggle spoilers and adjust flaps, is available using FAR v0.15.4.

#### Known Issues
* The 64 bit version of KSP in Linux chokes on two of the DDS textures in this package. Issue #298.

### Upcoming Changes in RasterPropMonitor v0.22.0

#### Fixes
* Switching from JSITransparentPod-enabled craft to JSINonTransparentPod craft no longer leaves IVA visible under some circumstances.  Courtesy forum user JPLRepo.
* The JSIHeadsUpDisplay optional camera has been restored.  Issue #320.

#### New Features
* JSIInternalRPMButtons now has `ButtonPrecisionMode` and `ButtonPrecisionModeState` to allow props to switch precision control mode on and off.  Issue #306.
* HUD vertical bars can now be configured with `enablingVariable` and `enablingVariableRange` to control when the vertical bar is visible.  Issue #311.
* TARGET_ALTITUDE now reports the altitude of celestial bodies when the active vessel is not orbiting the body.  Issue #305.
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

For prior changes, see [[Changes in previous versions]].
