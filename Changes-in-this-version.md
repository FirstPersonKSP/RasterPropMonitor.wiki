### Changes in RasterPropMonitor v0.28.0
For KSP 1.2 - RPM Build #13911

RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available. None of these mods are required - they simply provide additional IVA control or information options. Versions indicate the version of the mod that RPM was tested against.  ~~Strikethrough~~ indicates versions previously known to work that may or may not work now.

* Chatterer v0.9.91
* Docking Port Alignment Indicator v6.5
* ~~Ferram Aerospace Research v0.15.7.2~~
* Kerbal Alarm Clock v3.8.3
* MechJeb v2.6.0
* Pilot Assistant v1.13.0 (untested)
* RealChute v1.4.1.2

#### BREAKING CHANGE
* **ATTENTION IVA MAKERS**: Due to KSP's change from TextMesh to TextMeshPro, the color tags (eg `[#00ff00]` *must* be changed to an HTML-style format `<color=#00ff00>`).

#### CHANGES
* Patches for HullCam VDS are now being maintained in the HullCam mod, so the RPM external camera patches have been removed.  Issue #602.

#### FIXES
* RPM works with -force-glcore.  Issue #521.
* Fixed an error with global variables causing null dereference exceptions.  Issue #560.
* Compatible with KSP 1.2.  Issue #592, #601.
* Included fonts were re-exported to their correct size to fix the blurry fonts.  Issue #596.
* A bug in reflection that was exposed by Contract Configurator has been fixed.  Issue #600.

### Upcoming Changes in RasterPropMonitor v0.28.1
For KSP 1.2 - RPM Build #xxxxx

RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available. None of these mods are required - they simply provide additional IVA control or information options. Versions indicate the version of the mod that RPM was tested against.  ~~Strikethrough~~ indicates versions previously known to work that may or may not work now.

* Chatterer v0.9.91
* Docking Port Alignment Indicator v6.5
* ~~Ferram Aerospace Research v0.15.6.1~~
* Kerbal Alarm Clock v3.8.3
* MechJeb v2.6.0
* Pilot Assistant v1.13.0 (unverified - my PA tester is unavailable)
* RealChute v1.4.1.2

#### FIXES
* None yet.

For prior changes, see [[Changes in previous versions]].
