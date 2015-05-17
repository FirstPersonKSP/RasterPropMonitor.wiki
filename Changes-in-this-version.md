### RasterPropMonitor v0.19.3

For KSP 1.0.2.  MechJebRPM built against MechJeb 2.5.

####New Variables:
* EXTERNALTEMPERATURE and EXTERNALTEMPERATUREKELVIN report external temperature. Issue #177.
* LATERALBRAKEDISTANCE - estimate of how far the craft will travel if it used maximum thrust to kill horizontal velocity.  Issue #162.
* PODTEMPERATUREKELVIN reports the pod hull temperature in Kelvin.  PODTEMPERATURE reports the temperature in Celsius (like it did pre-1.0).  Issue #177.
* PODMAXTEMPERATURE and PODMAXTEMPERATUREKELVIN report the maximum pod temperature.  Issue #196.
* PODNETFLUX reports the flux affecting the pod - positive values mean temperature is increasing, negative values mean temperature is decreasing.
* SUICIDEBURNSTARTSECS - estimates how soon a full-thrust retrograde burn needs to start in order to land.  Issue #162.
* SURFSPEEDMACH - reports the surface speed as a Mach number (or zero in a vacuum).
* TARGETGROUNDDISTANCE - the distance between the vessel and the target, as measured on the ground.  Issue #162.

####New Features:
* HullCam VDS wide-angle camera is now supported.  Issue #189.
* New props in the library using stock models.
* A mechanical switch model in the prop library created by Alexustas, available under the terms of CC 3.0 BY-NC-SA, plus some props using them.
* Custom mapped variables, allowing IVA makers to rescale values.  Issue #202.
* Looping animation support in JSIVariableAnimator, as well as optional electrical charge consumption.  Currently only available for threshold variables.  Issue #197.

####Fixes:
* VesselView flicker has been resolved.  Issue #178.
* Can no longer EVA when the Astronaut Complex is level 1.  Issue #183.
* Max Thrust computation is correct when in atmosphere.  Issue #186.
* JSITransparentPod problem in the ASET ERS command pod is fixed.  Issue #201.

####Known Issues:
* The HUD looks bad in OpenGL.  Issue #155.
* The new IVAs introduced in KSP 1.0 do not have RPM patches.  Community contributions would be appreciated.  Issue #174.

### Upcoming changes in 0.19.4

####New Variables
* ENGINEFLAMEOUTALARM - triggered when any active engine flames out (out of fuel, out of oxygen, etc).

####New Features
* JSIGraphingBackground - allows multiple highly-configurable bar graphs and "indicator lamps" to be drawn on the background of a page.  Issue #203.
* JSIActionGroupSwitch can be configured to be disabled unless a separate switch identified by `perPodMasterSwitchName` is switched on.  Issue #169.
* New SURF MechJebRPM options (in the MJ menu and through RPMButtons callbacks) for surface prograde, retrograde, horizontal +, horizontal -, and Up (Vertical +).  Issue #206.
* JSIVariableAnimator can query an RPM button state (or any method in a module that takes no parameters and returns a bool) using `stateMethod`.
* MFD pages now "remember" which page was showing when they were switched away, and they restore that page when they're switched back.  Issue #207.
* Mk1 inline and M3 cockpit RPM treatments courtesy Enceos on the forum.

####Fixes:
* NREs initializing JSISwitchableVariableLabel have been eliminated (didn't affect game play, but did show up in the log).  Issue #209.
* Fixed JSITransparentPod (for real, this time).  Issue #205.
* A bug that caused the HUD ladder to flicker when on the launch pad (for rockets) has been fixed.  Issue #213.

For prior changes, see [[Changes in previous versions]].
