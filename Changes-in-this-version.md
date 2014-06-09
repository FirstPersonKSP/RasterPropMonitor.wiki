### RasterPropMonitor v0.17-dev

* A new system for addressing resources by name is meant to future-proof RPM against mods coming up with new resources. Every resource can now be addressed as SYSR_\<system name of resource in upper case\>. Old names for resources are now undocumented and deprecated.
* New variable ISLOADED_\<assembly name in upper case\> returns 1 if a specific plugin is loaded and 0 otherwise.
* New variable RPMVERSION reports the version number of RPM itself.
* New feature -- stored strings. RasterPropMonitorComputer module configuration can contain a 'storedStrings' parameter which is a list of pipe-separated strings, accessible as variables STOREDSTRING_0, STOREDSTRING_1, etc.
* JSIActionGroupSwitch module can now be configured to actually consume resources when toggling as well as when whatever it switches is active.
* MechJebRPM is now compiled against the latest development version of MechJeb. Since version numbering in MechJeb builds has been changed to accomodate Squad's plugin loader braindead versioning policies, this should make it possible to always use the most current version of MechJeb.
* SCANsatRPM is now compiled against the version of SCANsat maintained by technogeeky at https://github.com/S-C-A-N/SCANsat -- this should stay compatible throughout.
* The bundled version of ModuleManager has been updated to current.

For prior changes, see [[Changes in previous versions]].
