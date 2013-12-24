### RasterPropMonitor v0.12

#### Bugs fixed

* JSIExternalCameraSelector would start all parts with cameras in them in show FOV mode, which would create problems when loading a craft with a large number of them. It will now remember the state of FOV cones, so if you saved the craft with them off, they will remain off upon loading.
* More kicking to JSIPrimaryFlightDisplay. If that doesn't get you a correct target vector now, I don't know what will.
* Force roll settings would fail to change if force roll was actually enabled.
* Illegal characters would actually produce worse log spam than before. Fixed.
* ALTITUDEBOTTOM was actually returning nonsense instead of the altitude of the lowest point of the ship above the terrain. Fixed.
* Visual Enhancements clouds and city lights are now shown in cameras as good as they're probably ever going to, provided you're using release 6-3 of Visual Enhancements.
* Multi-mode engines should now be supported correctly for ISP and other calculations. Hopefully.
* Now the MechJebRPM plugin is compiled for the latest full release of MechJeb, which should maintain the MechJeb control menu compatibility for the subsequent development builds of MechJeb. Hopefully.

#### New features

* PartModules can now provide page and background handler functions, with certain restrictions.
* There is now a special reserved camera transform name, "CurrentReferenceDockingPortCamera", which always looks out from the current reference (i.e. 'control from here') docking port, if that reference transform is in fact a docking port. And you can change the current reference transform from the targeting menu, thus permitting you to look out of any docking port, no matter how many do you have or whether they're mod or stock. It works with JSISteerableCamera too.
* Consequently, the patch to include external camera selector modules into docking ports has been removed and the docking port cameras button has been freed up for other pursuits, because that feature makes separate docking cameras completely extraneous.
* By popular demand, the package now comes with an explicit external camera part, for those people who don't wish to use the ALCOR one.
* A new formatter extension lets you draw values as horizontal bar charts, handy for resource screens.
* Fonts can now be printed in half width and double width using tags. They are compatible with subscript/superscript, i.e. `[hw][sub]m/s[/hw][/sub]` will work just fine.
* Font definition files now permit you to create fonts that contain any unicode character. I.e. if you wanted to write page definition files in Russian without resorting to transliteration, now you can.
* A monitor can now have as many fonts as you like, provided their dimensions are the same, and they can be switched using [font...] tags.
* JSIVariableAnimator now supports handling multiple indicators using one instance of the module and shifting texture colors instead of animations.
* JSIActionGroupSwitch can also do color shifting in addition to animations.
* JSIInternalFlagDecal is the equivalent of the stock FlagDecal PartModule for use inside IVA -- now you can have a mission flag inside the IVA as well.
* Most components which can fail to initialise due to configuration errors will now display an unhelpful message saying that they're broken if that happens.
* Page locking/unlocking options to support touchscreen-style page selectors.
* There is now an option to plaster a texture over a page as the last step in rendering it, as well as do the same after the background has finished rendering but before text starts printing.
* New IVA patches for Mk1 pod, Mk1 cockpit, Mk1 lander can, Mk2 lander can, Cupola and Mk1-2 pod with much more monitors -- basically redoing the stock IVA prop placement entirely and preferentially using monitors for instruments, leaving stock instruments in only as backups when appropriate console space is available.
* A separate included patch completely guts the stock indicator panel and fits it with JSIVariableAnimator-driven lights, all of which actually work.
* JSISCANsatRPM now also displays AP/PE markers on orbits.
* New variables: STAGEREADY, APPROACHSPEED, VERTSPEEDROUNDED, TERRAINHEIGHT, GEARALARM, GROUNDPROXIMITYALARM, ISDOCKINGPORTREFERENCE, ALTITUDEALARM, TUMBLEALARM, SLOPEALARM, DOCKINGANGLEALARM, DOCKINGSPEEDALARM.


For prior changes, see [[Changes in previous versions]].
