### RasterPropMonitor v0.25.1
For KSP 1.1 - RPM Build #25955

RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available. None of these mods are required - they simply provide additional IVA control or information options. Versions indicate the version of the mod that RPM was tested against.  ~~Strikethrough~~ indicates versions previously known to work which may not work now.

* Chatterer v0.9.8
* Docking Port Alignment Indicator v6.2.1 BETA
* Ferram Aerospace Research v0.15.6
* ~~Kerbal Alarm Clock~~
* MechJeb v2.5.7
* Pilot Assistant v1.12.5
* RealChute v1.4

#### Fixes
* Misaligned text on some monitor pages has been fixed (faulty end-of-line processing).
* Resource queries on resources that are not present no longer lead to exceptions.  Issue #494.
* StringProcessor.FormatString wraps all formatting steps in try blocks to prevent unhandled exceptions.  Issue #501.
* Changed shader configuration to fix the Pink Blocks bug with some OpenGL renderers.  Issue #503.

#### New Feature
* External cameras now have a near plane distance of ~37cm, instead of 400cm, allowing nearby objects to obscure their view.  Issue #505.

### Upcoming Changes in RasterPropMonitor v0.26.0
For KSP 1.1.2 - RPM Build #xxxxx

RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available. None of these mods are required - they simply provide additional IVA control or information options. Versions indicate the version of the mod that RPM was tested against.  ~~Strikethrough~~ indicates versions previously known to work which may not work now.

* Chatterer v0.9.8
* Docking Port Alignment Indicator v6.3
* Ferram Aerospace Research v0.15.6.1
* Kerbal Alarm Clock v3.6.1
* MechJeb v2.5.7
* Pilot Assistant v1.12.5
* RealChute v1.4

#### Major Changes
* JSIAdvTransparentPods has now been split into its own project on GitHub.  For issues related to advanced transparent pods, visit https://github.com/JPLRepo/JSIAdvTransparentPods.  Issue #511.

#### Fixes
* NRE / missing formatting for custom RPM formats in JSIVariableLabel.  Issue #506.
* Mk2 Inline IVA disabled, since the stock IVA was updated.  If anyone wants to update the RPM IVA, feel free.  Pull request #512.
* Updated to ModuleManager 2.6.23.

#### New Features
* RPM can now set and get the speed units and reference speeds for Pilot Assistant, as well as toggle pausing PA.  Issue #449.
* `PODMAXSKINTEMPERATURE` and `PODMAXSKINTEMPERATUREKELVIN` report the max skin temperature of the pod in Celsius and Kelvin, respectively.  Issue #518.
* `AMBIENTTEMPERATURE` and `AMBIENTTEMPERATUREKELVIN` report the ambient temperature of the air outside the craft (ignoring any heating effects). Issue #518.
* `ORBITBODYSURFACETEMP` and `ORBITBODYSURFACETEMPKELVIN` provide the sea-level (or datum) temperature of the body being orbited. Issue #518.
* `TARGETBODYSURFACETEMP` and `TARGETBODYSURFACETEMPKELVIN` do the same thing for a targeted world. Issue #518.

For prior changes, see [[Changes in previous versions]].
