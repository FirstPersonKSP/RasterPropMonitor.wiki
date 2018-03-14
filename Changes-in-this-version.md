### Changes in RasterPropMonitor v0.29.3
For KSP 1.3.1 - RPM Build #14830

RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available. None of these mods are required. Versions indicate the version of the mod that RPM was tested against.  ~~Strikethrough~~ indicates versions previously known to work that are untested with the current RPM release.

* Chatterer v0.9.93
* Docking Port Alignment Indicator v6.7.0
* ~~Ferram Aerospace Research v0.15.9~~
* Kerbal Alarm Clock v3.8.5
* MechJeb v2.6.1
* ~~Pilot Assistant v1.13.0~~
* RealChute v1.4.4

#### FIXES
* RasterPropMonitor works with MechJeb dev builds #742 and later (but see notes in ATTENTION IVA MAKERS).

#### NEW FEATURES
* RPM's per-module data tracking (alternator output, engine performance, etc) can be overridden so RPM ignores certain parts, or ignore certain modules in parts.  By user Ser, Issue #648.

#### ATTENTION IVA MAKERS
* Due to changes in the MechJeb spaceplane autopilot interface, the following JSIMechJeb features are deprecated.  They work with MechJeb 2.6.1 or earlier, and they work with MechJeb dev builds #741 and earlier, but they will have no effect when using later versions of MechJeb: **ButtonSpacePlaneHoldHeading**, **ButtonSpacePlaneHoldHeadingState**, **SpaceplaneAltitudeProximity**, **SpaceplaneHoldAltitude**, **SpaceplaneHoldHeading**, **SpaceplaneGlideslope**, **SetSpaceplaneHoldAltitude**, **SetSpaceplaneHoldHeading**, and **SetSpaceplaneGlideslope**.
* The use of `cameraTransform` in the PAGE nodes of an MFD is deprecated.  This is an old code path that has been superseded by the `JSISteerableCamera` background node.  MFDs using a `cameraTransform` need to be updated, since support for this feature will be removed in an upcoming release.  Issue #621.

### Upcoming Changes in RasterPropMonitor v0.30.0
For KSP 1.4.1 - RPM Build #xxxxx

RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available. None of these mods are required. Versions indicate the version of the mod that RPM was tested against.  ~~Strikethrough~~ indicates versions previously known to work that are untested with the current RPM release.

* ~~Chatterer v0.9.93~~
* ~~Docking Port Alignment Indicator v6.7.0~~
* ~~Ferram Aerospace Research v0.15.9~~
* ~~Kerbal Alarm Clock v3.8.5~~
* ~~MechJeb v2.6.1~~
* ~~Pilot Assistant v1.13.0~~
* ~~RealChute v1.4.4~~

#### NEW FEATURES
* Ability to tell RPM to ignore certain parts or part modules in the per-module data tracking.  Feature by SerTheGreat.  Issue #648.
* Recompiled and rebuilt shaders for KSP 1.4.x.  **NOTE:** Remove the old installation prior to installing this version to avoid having stale asset bundles.  Issue #657.

#### ATTENTION IVA MAKERS
* Support for `cameraTransform` in the PAGE nodes of an MFD has been removed.  MFDs using `cameraTransform` need to be updated to use the `JSISteerableCamera` background node.  Issue #621.

For prior releases, see [[Changes in previous versions]].
