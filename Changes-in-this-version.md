### RasterPropMonitor v0.25.0
For KSP 1.1

RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available. None of these mods are required - they simply provide additional IVA control or information options. Versions indicate the version of the mod that RPM was tested against.  ~~Strikethrough~~ indicates versions previously known to work which may not work now.

* Chatterer v0.9.8
* Docking Port Alignment Indicator v6.2.1 BETA
* Ferram Aerospace Research v0.15.6
* ~~Kerbal Alarm Clock~~
* MechJeb v2.5.7
* Pilot Assistant v1.12.5
* RealChute v1.4

#### Breaking Changes
* RPM Assembly versioning now follows normal conventions, where the assembly version and assembly file version are linked.  This only affects mods that hard-link to the RPM code without using KSPFileAssembly (which is fixed a 0, 17).  If you're not a plugin writer, and you don't know what this means, you probably don't need to worry about it.
* JSITransparentPod is now obsolete (sorry for the short notice).  Support for it has been removed from RasterPropMonitor.  To replace it, JSIAdvTransparentPod, in its own DLL, is now included in the RPM distribution.  The new module takes advantage of the stock cutaway functionality.  Courtesy JPLRepo.  Issue #476.
* Not really breaking, _per se_, but the way persistent variables are stored has changed.  Craft that are in-flight will find some/many controls have been reset.  I recommend recovering crewed vessels before installing if updating a save from KSP 1.0.5 or earlier.  Issue #482.

#### Fixes
* KSP 1.1 compatibility.  Issue #474.
* Atmospheric density computations used for EASPEED and IASPEED have been updated to match FAR computations.  Issue #459.
* Engine temperature variables (HOTTESTENGINE*) no longer ignore internal temperature (stupid copy-paste bug).  Issue #460.
* Fixes for empty vessel descriptions to prevent null derefs courtesy phroggster.  Issue #466.
* Fixed not-working "NO SIGNAL" bug in background camera pages, courtesy phroggster.

#### New Features
* RPM can now interact with Chatterer.  RPM knows when the pod is talking to Capcom (or sending an SSTV) and when Capcom is talking to the pod.  Insta-chatter can be triggered by IVA button push.  Issue #292.
* JSICallbackAnimator provides most of the functionality of JSIVariableAnimator, but instead of polling its variable, the RasterPropMonitor vessel processor notifies JSICallbackAnimator that the variable has changed, reducing the processing workload.  Issue #343.
* SELECT variables can contain string literals, not just numbers and defined variables.  Issue #422.
* There is a new Mk1 Cockpit IVA courtesy DeputyLOL (note: the Mk1 _inline_ cockpit has not been updated).  Issue #428.
* Many new variables related to MNODE (decomposition of the maneuver into the orbital basis components, post-maneuver orbital parameters, and post-maneuver target intercept parameters).  Issue #451.
* The `transfer` function in JSIActionGroupSwitch can transfer directly from arbitrary defined and custom variables.  Issue #452.
* MATH variables support POWER (x^y), ANGLEDELTA (difference between angles in degrees), and ATAN2 (arctan), courtesy DeputyLOL.  Issue #465.
* JSIVariableLabel text coloring from a variable can now be controlled automatically, instead of having to use hash colors [#RRGGBBAA] in the formatter string to change the text.  This reduces the overhead on those labels when the only thing the formatting string is used for is to change the text color.  Issue #486.
* RasterPropMonitor now has a config file to control enabling extensive message logging.  It also contains an option to track variable query frequency (profiling / workload data).  Issue #488.
* New TIMEWARP meta-variables tell you when the craft is warping, and what the current warp rate is.  Issue #498.

#### Miscellany
* ModuleManager updated to 2.6.22
* Debug log spamming has been disabled by default.  People requiring support will need to enable RPM logging before submitting logs.  Issue #484.
* Multiple changes to reduce the amount of string duplication per-update with monitors.  Should help reduce garbage collection, maybe help with performance as well in glass cockpits.  Issue #487.

### Upcoming Changes in RasterPropMonitor v0.25.1
For KSP 1.1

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

For prior changes, see [[Changes in previous versions]].
