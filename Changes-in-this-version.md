### RasterPropMonitor v0.20.0

For KSP 1.0.2.  MechJebRPM linked to MechJeb 2.5.1.

#### Breaking Changes:
* Resource variables names deprecated in v0.17.0 have been removed.  If you start seeing names instead of numbers on your pages, you need to update your pages.
* An old upgrade MM patch (0.16-0.17-upgrade-patch.cfg) has been removed.  If some of your MFDs disappear, the IVA that used it needs to be updated.  The update can be done manually by finding the internal config file and replacing "RasterPropMonitorExampleMFD" with "RasterPropMonitorBasicMFD".

#### New Variables:
* DISTTOATMOSPHERETOP returns the vertical distance from the vessel to the top of the atmosphere (or a negative value if the craft is above the atmosphere, or there is no atmosphere).  Issue #221.
* IMPACTALARM returns 1 any time the surface velocity of the craft exceeds the `crashTolerance` rating of the pod.  This variable is intended for IVA makers in creating custom variables.
* Per-pod persistent variables can be queried with PERSISTENT_(variable name).  Keep in mind that persistent variables are case-sensitive, so this variable is, as well.  Issue #168.
* HEATSHIELDTEMPERATURE, HEATSHIELDTEMPERATUREKELVIN, HEATSHIELDTEMPERATUREFLUX - reports the temperature of the hottest heat shield on the craft (in Celsius and Kelvin), as well as the net flux on the part (to track whether it is heating or cooling).
* Plugin state functions can be queried using variable names of the form PLUGIN_(module):(function) - for instance, PLUGIN_JSIParachute:DeployParachuteState will return '1' if any parachutes have been deployed, or `0` if none have.
* ANGLEOFATTACK and SIDESLIP report ... angle of attack, and side slip angle.  When FAR is installed, FAR is used to compute these values.  Part of Issue #269.

#### New Features:
* JSISteerableCameras now has a parameter `skipMissingCameras` that will skip over missing cameras when the user changes cameras (next camera / previous camera).
* JSIActionGroupSwitch has a parameter `initialState` that can be used to set a switch to 'on' at startup.  This feature only applies to custom switches ('intlights' or 'dummy', or 'plugin' if the plugin function is missing).
* JSIActionGroupSwitch has a parameter `switchGroupIdentifier` that can be used to make a group of switches function like a "radio button group", where only one of the switches can be on at a time.
* JSIActionGroupSwitch also has paramaters `masterVariableName` and `masterVariableRange` that can be used to enable the switch only when the named variable falls within the specified range.
* JSISteerableCamera stores the index of its active camera in a special per-prop field, allowing the value of the index to be used like a regular defined variable.
* The Target Menu will use Docking Port Alignment Indicator names when DPAI is installed; otherwise, it displays the part name (such as "Clamp-o-Tron Docking Port").  Lots of internal changes on the target menu, as well.
* The External Camera page in the RPM stock MFD now uses JSISteerableCamera with `skipMissingCameras`, so only installed / existing cameras are displayed.  You now need to use the Prev / Next buttons to select cameras.
* The new module JSIParachute allows IVA buttons to control deploying and cutting parachutes.  If RealChute is installed, the player can also arm and disarm RealChute parachutes (in addition to deploying and cutting them).  Issue #239.
* New JSIInternalRPMButtons functions are available to select full throttle or cut throttle at the push of a button (the same as default US keyboard shortcuts 'Z' and 'X').
* Custom Variables can use defined variables for their range parameter, not just numbers.

#### Fixes:
* HORZVELOCITYRIGHT and HORZVELOCITYFORWARD both report surface-relative values.  HORZVELOCITYRIGHT is defined as the left-right component of the surface velocity vector, while HORZVELOCITYFORWARD is defined as the forward-back component of the surface velocity vector (where forward-back is derived from the cross product of local "up" and craft "right").  Issue #225.
* Tourists can no longer EVA, or use any RPM controls, for that matter.  Issue #219.
* Transparent pods that are not the root of a craft now show interiors correctly.  Issue #220.
* Lots of internal code refactoring (compute fewer variables per update to reduce computation costs of the update).
* DELTAV and DELTAVSTAGE provide better results when MechJeb is installed.
* Various time displays on the MFDs have been corrected to use the MET formatter instead of KDT.

#### Known Issues:
* The HUD looks bad in OpenGL. Issue #155.

### Upcoming changes in v0.21.0

For KSP 1.0.4.

#### Supported mod versions
RasterPropMonitor integrates with the following mods, providing additional control and information options when available.  None of these mods are required.  Versions indicate the version of the mod that RPM was tested against.

* [Docking Port Alignment Indicator](http://forum.kerbalspaceprogram.com/threads/43901) v6.2
* [Ferram Aerospace Research](http://forum.kerbalspaceprogram.com/threads/20451) v0.15.3.1
* [Kerbal Engineer Redux](http://forum.kerbalspaceprogram.com/threads/18230) v1.0.17.0
* [MechJeb](http://forum.kerbalspaceprogram.com/threads/124336) v2.5.1 dev build 482
* [RealChute](http://forum.kerbalspaceprogram.com/threads/57988) v1.3.2.3

#### Breaking Changes
* JSIHeadsUpDisplay has been completely rewritten.  Existing HUD configs written by other authors will have to be updated to the new format, or the HUD will only partially work.  One benefit of the change is that the "black HUD textures in OpenGL" bug is dead.
* JSIPrimaryFlightDisplay has been completely rewritten, as well.  Existing PFD (navball) configs will need to be updated, or you won't see much of anything.  Static Overlay textures have changed, as well (they now should be sized to match the size of the screen).

#### New Variables
* PERIOD_#HZ - a customizable periodic variable that toggles from 0 to 1 at the frequency specified by the '#' - for instance, PERIOD_2HZ toggles 0-1-0-1 every game second.  Any positive number may be used for the '#'.
* PODSKINTEMPERATURE - reports the skin temperature of the current command pod.
* When MechJeb is installed, PREDICTEDLANDINGLATITUDE, PREDICTEDLANDINGLONGITUDE, and PREDICTEDLANDINGALTITUDE will tell you where your vessel is likely to land.  All three return 0 if MJ is not installed or landing predictions are unavailable.  Issue #253.
* SCIENCECOUNT - a count of the number of experiments stored on the vessel, courtesy Tahvohck.
* TARGETLATITUDE, TARGETLONGITUDE - these are aliases for LATITUDETGT and LONGITUDETGT.
* TERMINALVELOCITY reports the terminal velocity at the vessel's current location.  It's not useful in space.

#### New Features
* MechJebRPM.dll is no longer required.  RPM will interface with MechJeb 2.5.1 without requiring a separate DLL.  If you are installing this version of RPM over an older version, please delete MechJebRPM.dll and BundledVariableHandlers.cfg.  Issue #251.
* MechJebRPMButtons now supports activating MechJeb's docking autopilot through ButtonDockingGuidance() and ButtonDockingGuidanceState().  Issue #253.
* JSIGimbal is now available for IVA developers.  At present, it supports the GimbalLock action and GimbalLockState state method.
* Related to MechJebRPM.dll no longer being needed: RPM will now automatically use MechJeb for some variables (DELTAV, DELTAVSTAGE, for instance), instead of using RPM's own internal computations.
* When FAR is installed, RPM will use FAR for TERMINALVELOCITY and DYNAMICPRESSURE.
* A JSIVariableAnimator using loop animations can now specify a "stop animation" using `stopAnimationName`.  When specified, this animation is called instead of stopping the "on" animation.
* JSISASMenu is now available.  This is a simple menu that allows toggling SAS as well as setting the SAS mode.  It is available on the default MFD as an alternate autopilot page.  Press the autopilot button to switch between MechJeb and SAS control.
* Formatting prefixes U2K (units to kilo-units) and U2M (units to milli-units) have been added to apply fixed scaling to defined variables.  U2K rescales the value by 1/1000 (for instance, it will convert ALTITUDE from meters to kilometers), while U2M rescales the value by 1000 (converting DYNAMICPRESSURE from kPa to Pa).  Issue #278.

#### Fixes
* MechJeb-reported DELTAV and DELTAVSTAGE are more accurate.
* Initialization error on entering flight has been fixed.  Issue #261.
* Pages using obsolete resource names have been fixed, courtesy user bgse.
* The HUD textures no longer appear black in OpenGL.  Issue #155.
* Resource consumption tests for JSIActionGroupSwitch have been fixed.  Partial fix for Issue #197.
* The sign of ROLL has been reversed to comply with MISB ST 0601.8 standards. Issue #273.
* Audio alarms are no longer fixed in space (causing them to fade as you move away).  Issue #250.

#### Miscellany
* Many of the PFD and HUD on-screen textures have been converted to DDS.
* More internal code reorganization.
* PFD and HUD use a custom shader.
* DYNAMICPRESSURE now reports Q in kPa, not Pa.

#### Known Issues
* The HUD ladder draws outside its bounds (drawing on the vertical strips / heading strip) when rolled.  Issue #272.

For prior changes, see [[Changes in previous versions]].
