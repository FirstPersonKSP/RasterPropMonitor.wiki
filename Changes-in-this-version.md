### Changes in RasterPropMonitor v0.26.0
For KSP 1.1.2 - RPM Build #19575

RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available. None of these mods are required - they simply provide additional IVA control or information options. Versions indicate the version of the mod that RPM was tested against.  ~~Strikethrough~~ indicates versions previously known to work which may not work now.

* Chatterer v0.9.8
* Docking Port Alignment Indicator v6.3
* Ferram Aerospace Research v0.15.6.1
* Kerbal Alarm Clock v3.6.1
* MechJeb v2.5.7
* Pilot Assistant v1.12.5
* RealChute v1.4.1.1

#### Major Changes
* JSIAdvTransparentPods has now been split into its own project on GitHub.  For issues related to advanced transparent pods, visit https://github.com/JPLRepo/JSIAdvTransparentPods.  Issue #511.

#### Fixes
* NRE / missing formatting for custom RPM formats in JSIVariableLabel.  Issue #506.
* Mk2 Inline IVA disabled, since the stock IVA was updated.  If anyone wants to update the RPM IVA, feel free.  Pull request #512.
* Updated to ModuleManager 2.6.24.

#### New Features
* RPM can now set and get the speed units and reference speeds for Pilot Assistant, as well as toggle pausing PA.  Issue #449.
* `PODMAXSKINTEMPERATURE` and `PODMAXSKINTEMPERATUREKELVIN` report the max skin temperature of the pod in Celsius and Kelvin, respectively.  Issue #518.
* `AMBIENTTEMPERATURE` and `AMBIENTTEMPERATUREKELVIN` report the ambient temperature of the air outside the craft (ignoring any heating effects). Issue #518.
* `ORBITBODYSURFACETEMP` and `ORBITBODYSURFACETEMPKELVIN` provide the sea-level (or datum) temperature of the body being orbited. Issue #518.
* `TARGETBODYSURFACETEMP` and `TARGETBODYSURFACETEMPKELVIN` do the same thing for a targeted world. Issue #518.
* `TARGETISPOSITION` returns 1 when the current target is a position target, -1 if there is no target, or 0 if there is a target, but it is not a position target.  Issue #520.

#### Known Issues
* Running KSP in Windows with -force-glcore causes RPM shaders to fail to load, resulting in pink blocks instead of text (along with other visual artifacts).  Issue #521.
* Undocking behaves badly (controls 'forget' what setting they were on, etc).

### Upcoming Changes in RasterPropMonitor v0.26.1
For KSP 1.1.2 - RPM Build #xxxxx

RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available. None of these mods are required - they simply provide additional IVA control or information options. Versions indicate the version of the mod that RPM was tested against.  ~~Strikethrough~~ indicates versions previously known to work which may not work now.

* Chatterer v0.9.8
* Docking Port Alignment Indicator v6.4
* Ferram Aerospace Research v0.15.6.1
* Kerbal Alarm Clock v3.6.1
* MechJeb v2.5.7
* Pilot Assistant v1.12.5
* RealChute v1.4.1.1

#### Major Changes
* Persistent variables and RPM's variable query pipeline have changed.  Ships in existing save games will "forget" settings, so you will need to flip a few switches to get everything back to where it was.
* The shell modules for JSITransparentPod and JSINonTransparentPod that provided warnings that obsolete modules were installed have been removed, since they caused problems for other mods.
* The foundations of this mod were completely redesigned with this update.  For most users, performance should be improved (particularly with complex IVAs, such as alexustas's ALCOR lander and Mk1-2 IVA - the example IVA included in this mod will not be impacted much).

#### Fixes
* Various problems with docking and undocking have been resolved.  Issue #524.
* JSIPilotAssistant.SetThrottleMode no longer incorrectly tried to change the horizontal hold mode; solution identified by DeputyLOL.  Issue #559.

#### New Features
* JSISteerableCamera now supports post-processing effect shaders with configurable parameters.  Current effects include grayscale (aka black-and-white), greenscale (aka night vision), a blur effect, and a noise effect (to simulate static in an analog television signal).  Additional effects are planned.  Issue #285.
* The JSIHeadsUpDisplay ladder can now be shifted from the center of the window by using the config field `horizonOffset`.    In addition, it can be turned on and off using `horizonEnableVariable` and `horizonEnableRange`. Issue #418.
* JSIInternalRPMButtons `GetEnginesPrimaryMode` and `SetEnginesPrimaryMode` reports whether any multimode engines are running in primary mode, and toggles all active MME, respectively.  Throttle setting can now be set using a numeric value.  Thrust reverser animations can now be tracked and controlled through JSIInternalRPMButtons.  Issue #430.
* JSISetInternalCameraFOV can be used to control hiding a Kerbal's head or entire body while in IVA, with per-seat settings.  Issue #437.
* RasterPropMonitor now uses an AssetBundle to contain all of the shaders and fonts used by the mod, which brings RPM into compliance with Unity 5.  Issue #477.
* The JSILabel module replaces JSIVariableLabel and JSISwitchableVariableLabel with more configuration options, including font selection and alignment, as well as non-emissive text.  Issue #486.
* Concurrent with the addition of JSILabel, RasterPropMonitor now bundles three fonts for use with JSILabel specifically for IVA prop use.
* Variables `CURRENTENGINEFUELFLOW` and `MAXENGINEFUELFLOW` report the fuel flow rate for all active engines in grams/second.  Issue #522.
* JSIInternalRPMButtons now has the methods `RecoverVessel` and `CanRecoverVessel`. The first method will recover a landed craft, and the second returns true when a craft can be recovered.  Issue #525.
* JSIVariableAnimator can apply a modulo operator to animations.  This is principally valuable for props that have an animated sweep hand that rotates more than once, such as the hands of altimeters.  Using this operator allows the hands to return to zero immediately, instead of having to "unwind" several laps.  Issue #526.
* Kerbals can be kicked out of the craft (err, "sent on EVA") using the Target Menu in the MFD.  Issue #530.
* Many props can use custom named colors.  This makes it easy for an IVA maker to change lighting colors by editing a value in one place instead of many.  Overrides for the named colors can be placed in the RasterPropMonitorComputer module, allowing per-part changes to those colors without having to clone parts.  Issue #532.
* `ELECOUTPUTALTERNATOR`, `ELECOUTPUTFUELCELL`, `ELECOUTPUTGENERATOR` and `ELECOUTPUTSOLAR` report power production from alternators, fuel cell (ModuleResourceConverter), generators, and solar panels, respectively.  Issue #540.
* `CURRENTINTAKEAIRFLOW` reports the airflow of all enabled intakes in grams/second.  Issue #541.
* Deployable solar panels can now be controlled through JSIInternalRPMButtons, and there are queries to determine if any deployable panels may be deployed, and whether any may be retracted.  Issue #545.
* JSIHeadsUpDisplay cameras can also apply post-processing effects, the same as JSISteerableCamera.  To make the feature more useful, the monochrome modes have a parameter `_Opacity` that can control how opaque / transparent they are.  Issue #554.
* `PERIODRANDOM_#` functions the same as `RANDOM`, except the value is updated every '#' update ticks, allowing for a low-frequency random number (good for blinking lights).  Issue #556.
* `ORBITBODYINDEX` and `TARGETBODYINDEX` return the index in the FlightGlobals table for the body the vessel is currently orbiting and the index for the currently-targeted celestial body (or -1 if there is no target, or it's not a body).  The indices are written to the log when RasterPropMonitor debug logging is enabled.  Issue #561.
* Deployable landing gear status and position can be queried through JSIInternalRPMButtons.  Wheel damage state, repairability state, and current stress can all be queried through JSIInternalRPMButtons, as well.  Likewise, the brake force tweakable can be queried and changed.  Issue #562.
* `RANDOMNORMAL` returns a random number that approximates a normal distribution with a mean of 0 and a stddev of 1.
* Monitors can use buttons located off-prop to select pages by including prop ID numbers to provide more flexibility in IVA design.

### Miscellaneous
* Updated to ModuleManager 2.6.25.

#### Known Issues
* Running KSP with -force-glcore causes RPM shaders to fail to load, resulting in pink blocks instead of text (along with other visual artifacts).  Issue #521.
* Nav waypoint markers no longer appear on the PFD navball.  Issue #539.

For prior changes, see [[Changes in previous versions]].
