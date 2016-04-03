### RasterPropMonitor v0.24.2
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

### Upcoming Changes in RasterPropMonitor v0.25.0
For KSP 1.1

RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available. None of these mods are required - they simply provide additional IVA control or information options. Versions indicate the version of the mod that RPM was tested against.

* Docking Port Alignment Indicator -v6.2-
* Ferram Aerospace Research -v0.15.5.2-
* MechJeb -v2.5.5-
* Pilot Assistant -v1.12.3-
* RealChute -v1.3.2.4-

#### Fixes
* KSP 1.1 compatibility.
* Atmospheric density computations used for EASPEED and IASPEED have been updated to match FAR computations.  Issue #459.
* Engine temperature variables (HOTTESTENGINE*) no longer ignore internal temperature (stupid copy-paste bug).  Issue #460.
* Fixes for empty vessel descriptions to prevent null derefs courtesy phroggster.  Issue #466.
* Fixed not-working "NO SIGNAL" bug in background camera pages, courtesy phroggster.

#### New Features
* MATH variables support POWER (x^y), ANGLEDELTA (difference between angles in degrees), and ATAN2 (arctan), courtesy DeputyLOL.  Issue #465.

#### Miscellany
* ModuleManager updated to x.x.x

For prior changes, see [[Changes in previous versions]].
