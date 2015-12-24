### RasterPropMonitor v0.24.1
For KSP 1.0.5

RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available. None of these mods are required - they simply provide additional IVA control or information options. Versions indicate the version of the mod that RPM was tested against.
* Docking Port Alignment Indicator v6.2
* Ferram Aerospace Research v0.15.5.2
* MechJeb v2.5.3 dev build 520
* Pilot Assistant v1.12.1
* RealChute v1.3.2.4

#### Fixes
* HORZSPEED no longer generates a NaN sometimes (like when sitting on the runway).  Issue #431.
* RPM no longer generates exceptions during menu load.  Issue #433.
* Fixed some precision problems when looking at large numbers (such as UTSECS) as part of MATH_ custom variables.  Issue #440.
* Looping audio continues to play when exiting / re-entering IVA.  Issue #446.
* JSIRadar no longer tries to lock on to targets when it's not on the active vessel.

#### New Features
* A JSIActionGroupSwitch can now be configured to function as a momentary switch by setting `momentarySwitch = true` in its config.  A momentary switch is 'on' only which the switch is held.  Issue #312.
* JSIPilotAssistant allows RasterPropMonitor to interact with the [Pilot Assistant](http://forum.kerbalspaceprogram.com/threads/100073) mod.  Issue #368.
* `TARGETPLANELAUNCHTIMESECS` provides a countdown until a target's orbital plane crosses the craft's launch site.  Issue #421.
* JSIInternalRPMButtons methods TrimNeutralState, SetAllTrimNeutral, SetPitchTrimNeutral, SetPitchTrim (and their Roll and Yaw siblings) allow setting trim, as well as determining if the trim parameters are all near neutral.  Issue #434.
* `TIMEOFDAYSECS` returns the time of day (the hours, minutes, and seconds of UT), correctly calibrated to Kerbin time or Earth time, depending on the game's configuration.  Issue #436.
* `HOTTESTPARTTEMP`, `HOTTESTPARTMAXTEMP`, `HOTTESTPARTTEMPRATIO` and `HOTTESTPARTNAME` provide the hottest part's current temperature (in K), its maximum temperature, its temperature ratio (current / max), and the name of the part.  "Hottest" is defined as the part whose temperature is closest to the max temp.  It checks skin temperature as well as internal temperature.  `HOTTESTENGINETEMP`, `HOTTESTENGINEMAXTEMP`, and `HOTTESTENGINETEMPRATIO` do the same thing, but only considering engines (parts with ModuleEngines or ModuleEnginesFX).  Issue #438.
* `TIMETOATMOSPHERESECS` returns the time until the next time the craft crosses the edge of the atmosphere, or 0 if the craft doesn't enter / exit the atmosphere.  Issue #447.
* JSIMechJeb:MatchVelocities allows MechJeb to generate a "match velocities at closest approach" maneuver.  JSIMechJeb:MatchVelocitiesState returns true when MJ can generate such a maneuver.
* Resource consumption (SYSR_\*DELTA and SYSR_\*DELTAINV) are updated every time other values are updated, so gauges tracking resource consumption are much more responsive.

#### Miscellany
* Mk1 cockpits no longer have RPM-enabled IVAs, since the stock IVAs have changed.  The config files have been renamed to .noconfig so KSP doesn't try to load them.
* Tinkering to possibly improve behavior and performance.

#### Known Issues
* Using a MATH_ subtraction variable will spam the log with debug messages.  Issue #450.
* RPM is unable to set speed in Pilot Assistant v1.12.3.  Issue #453.

### Upcoming Changes in RasterPropMonitor v0.24.2
For KSP 1.0.5

RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available. None of these mods are required - they simply provide additional IVA control or information options. Versions indicate the version of the mod that RPM was tested against.
* Docking Port Alignment Indicator v6.2
* Ferram Aerospace Research v0.15.5.2
* MechJeb v2.5.5
* Pilot Assistant v1.12.3
* RealChute v1.3.2.4

#### Fixes
* Log spamming when using MATH_ subtraction variables has been eliminated.  Issue #450.

#### New Features
* Configurable horizontal bars in JSIHUD, allowing for scrollable displays other than the heading strip.  Issue #329.
* MAPPED variables may now use variables for the mapped range, not just numbers.  Issue #456.

For prior changes, see [[Changes in previous versions]].
