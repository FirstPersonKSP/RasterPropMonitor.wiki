### RasterPropMonitor v0.10

Special thanks to MOARdV who is responsible for numerous bug fixes and improvements in this release.

### Bugs fixed
* The SI prefix formatter is now very definitely behaving to spec.
* Targeting variables now correctly handle special targetable types introduced by MechJeb, i.e. a point on the ground, as well as their names.
* Targeting variables applicable to celestial bodies will now return correct information about those.
* Cameras will now try to show the effects produced by the Visual Enhancements mod. I'm not sure I like the results, but it's better than nothing. Proper support will be available when an upcoming release of Visual Enhancements gives unique names to the special camera objects it creates.
* Color tags were handled incorrectly in cases of two consecutive color tags or a color tag ending the line with no subsequent spaces, which is now fixed.
* JSISCANsatRPM now correctly draws lines that cross the map around the back, which it previously had to avoid drawing at all.
* InternalCameraTargetHelper will now prevent all doubleclicking from clearing your target while you're in IVA, not just doubleclicking that results in looking through windows. If you dislike that behaviour, you just need to remove `MODULE {name=InternalCameraTargetHelper}` from configuration.
* Time to impact calculations should handle descent in atmosphere and under acceleration better.
* Some inconsistencies in monitors handling the absence of electric charge in the ship were fixed.

### New features
* One more small breaking API change before I catch anyone else using it, hopefully the last one of those: Background handlers now receive the cameraAspect as a parameter beyond the actual RenderTexture. Which means that JSIPrimaryFlightDisplay no longer needs the screenAspect parameter and will ignore it.
* There are now custom string formatters for degrees-minute-second coordinates and time. Variables that previously returned either of that as pre-made strings still work, but **are deprecated and no longer documented,** to be removed no later than in v1.0. Yes, you need to go through your page definition files again, but on the up side, you can customise the way these values are displayed to a much higher degree now.
* The newly introduced JSITargetMenu page handler does exactly what it says on the tin -- gives you an on-monitor-screen menu to select a target. Yes, it can select a docking port.
* JSISCANsatRPM can now draw arbitrary lines on the map, which permits you to draw airstrip approach "funnels" and other useful information. There are no such markings bundled with the package yet, because nothke, who originally requested this feature, has not yet sent any in, and I have no clue where they should be. :)
* JSIExternalCameraSelector now has an option to apply extra rotation to the camera transform, which is handy if you're using it with a model you cannot edit. That involves a minor change for the requirements to create a part for it deliberately -- please check the manual.
* JSIPrimaryFlightDisplay now also displays a docking orientation marker the same way the *Navball docking alignment* mod does it.
* Resources from Extraplanetary Launchpads, KSP Interstellar and Near Future are now available by name. 
* All named resources and alphabetically listed resources now also have variables that return percent of total capacity as a number from 0 to 1.
* Reference information about planetary bodies is now available as variables, for body currently being orbited and for a target celestial body.
* New ATMOSPHEREDEPTH variable lets you replace the stock atmosphere depth gauge.
* Multiple pages within the same monitor can now coexist on the same button. They will be cycled between when this button is pressed. This ensures the example prop will remain in service for quite a while. :)
* Cameras can now optionally have their zoom levels (i.e. FOV) controllable by globalButtons.
* Patches to put monitors into Mk1 and Mk2 lander cans and an improved patch adding an extra monitor into Mk1-2 pod courtesy of therealcrow999 are now included.
* Supplied patch for docking ports now also adds cameras to all IACBM and SDHI docking ports. *(Except the developer preview version. Because sumghai mentioned native RPM use in Karmony IVAs.)*
* Patches to put monitors in B9 cockpits courtesy of Nazari are now included. This is completely unofficial -- should bac9/Taverius decide to do that themselves or complain about this inclusion, these patches will be discontinued.

Please pay special attention to [documentation on new formatters](https://github.com/Mihara/RasterPropMonitor/wiki/Writing-page-definition-files). See the **full [list of deprecated variables and their suggested replacements](https://github.com/Mihara/RasterPropMonitor/wiki/Variables-deprecated-in-v0.10).**

I think I'll finalise version 1.0 once KSP 0.23 is well tested. At that time, deprecated variables will be gone.
