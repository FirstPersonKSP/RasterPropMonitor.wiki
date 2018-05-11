### Changes in RasterPropMonitor v0.30.0
For KSP 1.4.1 - 1.4.3 - RPM Build #14726

RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available. None of these mods are required. Versions indicate the version of the mod that RPM was tested against.  ~~Strikethrough~~ indicates versions previously known to work that are untested with the current RPM release.

* ~~Chatterer v0.9.93~~
* ~~Docking Port Alignment Indicator v6.7.0~~
* ~~Ferram Aerospace Research v0.15.9~~
* ~~Kerbal Alarm Clock v3.8.5~~
* ~~MechJeb v2.6.1~~
* ~~Pilot Assistant v1.13.0~~
* ~~RealChute v1.4.4~~

#### KNOWN ISSUE
* Certain MFD components are rendering inverted on DX9 (PFD navball + textures, camera display).  Issue #659.

#### NEW FEATURES
* Ability to tell RPM to ignore certain parts or part modules in the per-module data tracking.  Feature by SerTheGreat.  Issue #648.
* Recompiled and rebuilt shaders for KSP 1.4.x.  **NOTE:** Remove the old installation prior to installing this version to avoid having stale asset bundles.  Issue #657.

#### ATTENTION IVA MAKERS
* Support for `cameraTransform` in the PAGE nodes of an MFD has been removed.  MFDs using `cameraTransform` need to be updated to use the `JSISteerableCamera` background node.  Issue #621.

### Upcoming Changes in RasterPropMonitor v0.30.1
For KSP 1.4.1 - 1.4.3 - RPM Build #xxxxx

RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available. None of these mods are required. Versions indicate the version of the mod that RPM was tested against.  ~~Strikethrough~~ indicates versions previously known to work that are untested with the current RPM release.

* ~~Chatterer v0.9.93~~
* ~~Docking Port Alignment Indicator v6.7.0~~
* ~~Ferram Aerospace Research v0.15.9~~
* ~~Kerbal Alarm Clock v3.8.5~~
* ~~MechJeb v2.6.1~~
* ~~Pilot Assistant v1.13.0~~
* ~~RealChute v1.4.4~~

#### FIXES
* The mass of the JSI external camera has been reduced from 40kg to 4kg.  Thanks to GitHub user Corax for the recommendation.  Issue #661.
* The Mk1 cockpit has had some prop orientation problems fixed.  Thanks to KSP forum user Levelord for the fix.

For prior releases, see [[Changes in previous versions]].
