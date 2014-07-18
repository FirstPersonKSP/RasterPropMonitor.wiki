### RasterPropMonitor v0.18-dev

This is (mostly) a maintenance release corresponding with the release of KSP 0.24 and includes certain minor renovations.

* A minor change in version numbering policy -- version numbers now change after a release, not before. This should not affect anyone.
* MechJeb version 2.3 is now required if you want interfacing with MechJeb. *(That's the earliest version that runs with 0.24 anyway, I believe.)*
* KSP-AVC version-file format is now supported for stating the version of RPM.
* SCANsat will support RPM directly in the release that should be uploaded very soon. As such, SCANsatRPM.dll is no longer supplied -- if you have the appropriate version of SCANsat installed, it will Just Work. If you still somehow have any copies of SCANsatRPM.dll in your game, get rid of them.
* Bundled version of ModuleManager updated to current.

Bugs fixed:

* The lost texture on the primitive camera model has been returned.
* The model for the internal flag plate prop has been updated with a new one that correctly handles transparent flag textures, but is otherwise identical.

New features:

* FUNDS, REPUTATION variables show what you would expect.

For prior changes, see [[Changes in previous versions]].