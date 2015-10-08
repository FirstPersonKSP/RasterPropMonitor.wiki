### RasterPropMonitor v0.23.0

For KSP 1.0.4.

#### Supported Mod Versions
RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available.  None of these mods are required - they simply provide additional IVA control or information options.  Versions indicate the version of the mod that RPM was tested against.

* [Docking Port Alignment Indicator](http://forum.kerbalspaceprogram.com/threads/43901) v6.2
* [Ferram Aerospace Research](http://forum.kerbalspaceprogram.com/threads/20451) v0.15.5.1
* [MechJeb](http://forum.kerbalspaceprogram.com/threads/124336) v2.5.3
* [RealChute](http://forum.kerbalspaceprogram.com/threads/57988) v1.3.2.3

#### Fixes
* The HUD ladder texture and navball texture have been resized to help with some video card / driver combinations that do not like their dimensions.  Appears to resolve Issue #298 and Issue #355.
* YAW* variables now report values in the range of [-180, 180], so you can tell when the direction you're interested in is behind you.

#### New Features
* JSIKAC (see [[Action handlers]]) provides access to some Kerbal Alarm Clock information (specifically, information on the current vessel's alarm count and next alarm).  Issue #144.
* JSIRadar (see [[Part modules]]) is a new PartModule that will automatically target vessels.  There are many options to tune the behavior (range, scan angle, and optional rules for maintaining target lock).  Issue #336.
* JSIInternalRPMButtons (see [[Action handlers]]) `DockUndock` and `DockDetach` allow a button / switch to undock or release something attached to a docking port.  `DockDocked`, `DockAttached`, and `DockReady` provide status.  `RadarEnable` and `RadarEnableState` provide RPM control over JSIRadar modules.  Issue #336.
* [[Triggered Events]] can be defined to cause RPM to trigger events automatically when proper conditions are met.  Issue #321.
* JSIVariablePageTextSwitcher (see [[Page handlers]]) now supports multiple pages with separate conditions on each.  Issue #344.
* [[Custom variables]] that can do math operations on multiple defined variables (add, subtract, multiply, divide, max, and min), as well as a couple of predefined constants to convert meters to feet and m/s to knots.  Issue #353.
* Waypoint navigation markers appear on the Primary Flight Display (MFD NavBall).  Issue #152.
* Transparent pods [[Part modules]] now have a button on the part menu (right-click menu) in the VAB and during flight to control whether the pod IVA is always drawn, never drawn, or drawn only when it is the active reference part or on mouseover.  Transparent Pods also have a tuning option in the config to control the distance where they will stop rendering their IVA (no sense drawing IVA when the craft is too far away to see the IVA).  Issue #361.  Courtesy JPLRepo, who also made a few other performance tweaks in the transparent pod code as well.
* `TIMETOIMPACTSECS` will use MechJeb's landing computer (when MechJeb is installed and the computer enabled) to predict the time to impact.  This value can also be queried with JSIMechJeb:GetLandingTime.
* The RPMVesselComputer can be told to update variables by external mods using reflection to call the public method RPMVesselComputer.UpdateVariables().  Courtesy ndevenish.
* JSINumericInput (see [[Prop Modules]]) allows for persistent variables to be changed by button presses, which dovetails in with...
* JSIActionGroupSwitch (see [[Prop Modules]]) now has a `transfer` actionName, which allows the value stored in a persistent variable to be read from a plugin method or written to a plugin method.
* JSIMechJeb (see [[Action handlers]]) can now enable spaceplane guidance autoland and hold altitude/heading.  It is also able to provide the current target altitude and heading, as well as glideslope, and it can provide a simple yes/no response to whether the aircraft is within 500 meters of the target altitude.  In addition, the new `transfer` action in JSIActionGroupSwitch can be used to set ascent guidance target altitude, spaceplane hold heading, spaceplane hold altitude, and spaceplane landing glideslope.

#### New Variables
* New variables `LIFT`, `DRAG`, `LIFTACCEL`, and `DRAGACCEL` report the lift and drag forces in kN and m/s^2.  These values work with stock aerodynamics and FAR.
* `TARGETLAUNCHTIMESECS` can be used to count down for a timed launch when a craft is targeted.  It is roughly tuned for a low-to-mid altitude target over Kerbin.
* `YAWSURFPROGRADE`, `YAWSURFRETROGRADE` and their `PITCH` companions join the other `YAW*` and `PITCH*` variables.
* `RADARALTVERTSPEED` provides a smoothed measure of the vertical speed as measured by the radar altimeter.  Be aware that radar altitude is very noisy, especially at higher speed over land.
* `MAXISP` reports the weighted maximum ISP of enabled engines (it can be used with `REALISP` to determine when engines are below their maximum efficiency).

#### Miscellaneous
* MFD button configs have been updated for new SCANsat v14.2 features, courtesy DMagic.  These will not affect the stock MFDs, but it provides a reference if you're going to add SCANsat to a different MFD.
* The JSIGimbal plugin has been removed.  GimbalLock and GimbalLockState are part of JSIInternalRPMButtons.  A backwards-compatibility map to support JSIGimbal will remain available for a couple of releases, so please update any props you have that currently use JSIGimbal.
* Many, many internal changes.  Of note for modders writing plugins that interface with RPM, you no longer need a PersistenceAccessor to call ProcessVariable().

#### Known Issues
* None

### Upcoming Changes in RasterPropMonitor v0.23.1

#### Fixes
* InvalidCastException in JSIInternalBackgroundNoise is fixed (and several other potential ICE errors were fixed as well).  Issue #383
* Wiki documentation for JSINumericInput's switchSound and switchSoundVolume were corrected.  Issue #384.
* JSIMechJeb SpaceplaneHoldHeading* and SpaceplaneAutoland* now work (an overlooked typo in the name caused them to fail). Issue #385.
* Error in JSIHeadsUpDisplay where the horizon texture was not sized correctly in the window has been fixed.  Issue #386.
* JSIActionGroupSwitches using plugin state methods failed to respond correctly to forced shutdown events.  Issue #392.
* Plugin handlers were failing to initialize.  Issue #393.
* NULLREF errors in the VAB with transparent pods have been fixed, courtesy JPLRepo.
* Problems with IVA portraits and transparent pods have been fixed, also courtesy JPLRepo.

#### New Variables
* YAWRATE, PITCHRATE, and ROLLRATE report the rate of change (degrees per second) on each axis based on an inertial reference (vessel.angularVelocity).  Issue #387.
* SELECT_ variables (see [[Custom Variables]]) return different variables depending on the evaluation of control variables (similar to JSIVariablePageTextSwitcher).  Issue #389.
* THRUSTMAXRAW, EFFECTIVERAWTHROTTLE return THRUSTMAX and EFFECTIVETHROTTLE when ignoring the thrust limit tweakable on the engines.
* THRUSTLIMIT returns the current setting of the thrust limit tweakable (as a weighted average if multiple engines have different settings).
* JSIInternalRPMButtons now has GetSASMode and SetSASMode to allow directly setting SAS mode using JSINumericInput.

#### New Features
* JSIActionGroupSwitch, JSIInternalBackgroundNoise, and RasterPropMonitor all now have a `resourceName` variable used to determine if there is sufficient power to run the prop (when the option `needsElectricCharge` is true).  This resourceName uses a defined variable (by default, 'SYSR_ELECTRICCHARGE'). Issue #397.
* Related, the JSIVariableAnimator now allows specifying a `resourceName` for the consumption of resources.  In this case, it's the resource's internal name ('ElectricCharge' if none is specified).  Issue #397.
* JSIVariableAnimator VARIABLESET groups can use `maxRateChange` to control how quickly an animation can transition from off to on.  This value indicates how many times per second the animation can switch from full on to full off (and vice versa), so a '2.0' means it takes 1/2 second for the animated object to go from off to on.  This field can be used to supply effects like an incandescent bulb fade to a color animation, and to simulate mechanical limits on 'physical' props like gauge needles.  Issue #402.
* MATH_ variables now can return MAXINDEX and MININDEX, which return the index (starting at 0) of the maximum or minimum value, respectively.  Issue #407.
* JSIActionGroupSwitch now has optional parameters `loopingSound` and `loopingSoundVolume` that can play an audio loop while the switch is on.  This sound can be used in addition to `switchSound`.  Issue #408.

#### Miscellaneous
* Internal redesign of variable fetching logic to (hopefully) reduce CPU demand during updates.

#### Known Issues
* None

For prior changes, see [[Changes in previous versions]].
