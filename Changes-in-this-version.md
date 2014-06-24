### RasterPropMonitor v0.17-dev

#### Breaking changes

* A new system for addressing resources by name is meant to future-proof RPM against mods coming up with new resources. Every resource can now be addressed as SYSR_\<system name of resource in upper case\>. Old names for resources are now undocumented and deprecated. They will keep working for a few more months, but in version 1.0 at the latest they will be gone.
* Due the the introduction of JSITransparentPod, the example model of the MFD had to be replaced with a new one. *(The old one has broken colliders, which cause Unity to complain profusely when it is exposed to rigors of real space.)* The new one has identical dimensions and orientation, but has more buttons, which is likely to screw up your customization.
* Since I had to introduce a new model, I reorganized the structure of the distribution to finally settle the question 'Mod X wants to use RPM, but it messes with the rest of my pods' for good. It is recommended that the users delete GameData/JSI/RasterPropMonitor **AND** GameData/MechJeb2RPM completely before installing this version. Please double check your IVAs using RPM and look at the fresh Distribution Notes in the wiki.
* Because blizzy78 told me that Mu finally disclosed how KSPAssembly and KSPAssemblyDependency work, *(why isn't this written anywhere?)* MechJebRPM.dll no longer requires it's own separate GameData directory. So now it lives in JSI/RasterPropMonitor/Plugins where it should have been from the start.
* Just in case, the files will continue henceforth to have the AssemblyVersion number of 0.17.0.0, to facilitate things for people who hardlink to RPM instead of using the API cleanly like they should. *(Yes, HoneyFox, that's about you.)* The actual visible version of the DLL is kept in AssemblyFileVersion instead, and that is what will change in the future. That should further cut down on the number of incompatibilities.
* A side effect of the above, the modified IndicatorPanel prop is now called IndicatorPanelRPM, and no longer attempts to install itself into every pod that ever used IndicatorPanel.
* At the request of K3|Chris, a contributor to B9 Aerospace, the patches for B9 cockpits were moved to GameData/B9_Aerospace/RPM/Patches, so be careful when installing if you want to keep your B9 cockpits with RPM monitors. In the upcoming release of B9, B9 components will natively include RPM support and overwrite these files. When this happens, the next RPM release will no longer include them.

#### Bug fixes

* UTSECS did not observe Kerbin time game setting. Oops.
* MechJebRPM is now compiled against the latest development version of MechJeb. Since version numbering in MechJeb builds has been changed to accomodate Squad's plugin loader braindead versioning policies, this should make it possible to always use the most current version of MechJeb. Due to API changes in MechJeb, a developer build number 254 or later is required, though.
* SCANsatRPM is now compiled against the version of SCANsat maintained by technogeeky at https://github.com/S-C-A-N/SCANsat -- this should stay compatible throughout. Use the 6.0 build of SCANsat with the SCANsatRPM.dll from this package. In the foreseeable future, SCANsatRPM will be integrated into SCANsat proper, and this particular source of annoyance will be gone.
* The bundled version of ModuleManager has been updated to 2.1.5.

#### New features
* New variable ISLOADED_\<assembly name in upper case\> returns 1 if a specific plugin is loaded and 0 otherwise.
* New variable RPMVERSION reports the version number of RPM itself.
* Stored strings. RasterPropMonitorComputer module configuration can contain a 'storedStrings' parameter which is a list of pipe-separated strings, accessible as variables STOREDSTRING_0, STOREDSTRING_1, etc.
* JSIActionGroupSwitch module can now be configured to actually consume resources when toggling as well as when whatever it switches is active.
* JSISelectivelyVisibleProp module permits you to make a prop that is only visible to the occupant of one specific seat, which is handy for transparent projection HUD displays.
* The JSITransparentPod module will clean your pod windows just like the infamous sfr's plugin would. The drawback is that you can't see any internals within transparent pods if you are IVA. I'm not sure this KSP limitation is possible to work around -- the challenge isn't that you can't see them, the challenge is that you would see double. Warning, this is still highly experimental because I keep finding new things wrong with it.
* Access to pages can now be limited depending on whether a specific tech has been purchased in career mode.
* New variables: SEMIMAJORAXIS, TARGETSEMIMAJORAXIS
* A patch to add RPM into K-P0110 capsule by Ledenko is now included, up until the time Ledenko decides to make his own.

For prior changes, see [[Changes in previous versions]].