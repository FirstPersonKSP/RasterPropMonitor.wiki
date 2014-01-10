### RasterPropMonitor v0.13-dev

#### Bug fixes

* Adjustments to conditions for DOCKINGSPEEDALARM, GEARALARM, ALTITUDEALARM, SLOPEALARM to be slightly less conservative.
* DOCKINGANGLEALARM would not detect negative angles. Fixed.
* GROUNDPROXIMITYALARM considerably more sensible now.
* Thrust calculation now properly accounts for limiting maximum thrust with tweakables.
* Indicator panel replacement had a broken FUEL indicator due to a typo.

#### Breaking changes

* Module functions have been consolidated to simplify some things and enable certain new features. Everywhere you would previously write "JSIInternalPersistence", you need to replace it with "RasterPropMonitorComputer" instead. There's a ModuleManager patch included to that will do it automatically, but it's best that you update for this. Saves should not be affected, except by losing non-critical persistence information.
* JSISetInternalCameraFOV can now also set the internal camera's maximum rotation and pitch to enable you to see those hatch handles that you can't normally get at, but the syntax has changed completely to enable doing this per-seat. Well, it's not like anyone used this module before anyway, so nobody should be affected.

#### New features

* You can now use vessel descriptions *(you did know KSP had them for a while, didn't you?)* to record your action group assignments *(On a new line, 'AG0=Air brakes', etc)* and the capsules to have buttons with actual labels with what you wrote, providing an equivalent of the Firespitter's FSInfoPopup that works in line with RPM components. The rest of the text can be available on a monitor page.
* SCREENSHOT! as the debug logs like to say. If you're currently in IVA and controlling a kerbal, *(rather than just watching with a camera from an InternalCameraSwitch)* pressing F1 to take a screenshot will also make every monitor in the capsule take a screenshot of it's own screen and save it directly to your screenshots directory -- which is very handy both for debugging monitor output and for mementos. Beware of screens with transparent backgrounds -- they will stay transparent.
* JSISteerableCamera now has an optional targeting crosshair that points at the original pre-steering direction of the camera and changes size with zoom.
* JSIVariableLabel now has an extra option for labels which you don't expect to change after being created. Labels that can't change after being created because they don't contain variables work like that by default.
* JSITargetMenu will now give you the direction a docking port is pointing into relative to the capsule you're in (when you're selecting a reference part) or to the target vessel's reference part (when you're selecting a target port) which will help figuring out which port is which.
* JSITargetMenu now also has an 'Undock' submenu which will decouple pre-attached or undock docked ports without going out of IVA. Be careful with that.
* Kerbal Space Center has been forced to cough up access to SURGEON console. Crew list now permits you to access the data on STUPIDITY, COURAGE, BADASS -- which was kind of obvious, just nobody wanted it, but most importantly, current WHEE and PANIC levels. Which are the base values that go into facial expressions of your Kerbals and can be used to construct a biomonitor.
* There is now also a separate pod-local crew list as opposed to the vessel-global list it was previously.
* JSIInternalEVAHatch allows the kerbal you currently control in IVA to go EVA by doubleclicking on the hatch from the inside.
* Stock IVAs that have visible hatches or hatch handles on the inside -- namely, Mk1 pod, Mk1 lander can, Mk2 lander can, cupola and the crew cabin have been equipped with this feature. Mk1-2 pod needed a new prop to be the hatch -- the stock IVA itself seems to be welded shut otherwise. Mk1 cockpit had a special handle installed. The location you want to click is the hatch handle in Mk1 pod, a handle in Mk1 cockpit, and the middle of the cross on the door everywhere else.
* JSIExternalCameraSelector can now also translate camera transforms for better compatibility with Hullcam VDS. The package now comes with a patch that makes Hullcam VDS cameras into RPM external cameras where possible.
* JSIVariableAnimator can now also rotate and translate transforms.
* Which enabled the packaged Mk1 cockpit IVA to have knobs showing current trim settings without adding any extra models or textures.
* Bar formatter now has an option to fill the string right to left rather than just left to right, as well as terminate it with a different character.
* Courtesy of MOARdV, we now have a full implementation of the data you would typically get from the Protractor plugin, i.e. phase angles, ejection angles and other things helpful in computing interplanetary transfers.
* Likewise, MOARdV actually completed what I couldn't and made JSIHeadsUpDisplay, an aviation-style primary flight display module, with 'ladder' instead of the usual navball.
* But most importantly, he actually wrote JSIOrbitDisplay -- an on-screen representation of orbital map. There's still a few more things it needs before we'll call it complete, but that's already good enough for most purposes.
* It is now possible to have context-aware page buttons, though the syntax is kind of convoluted. This involves lots of extra new options for PAGE blocks.
* By request, for added realism, there are now options to make the cameras randomly cut out for a random number of frames.
* Resource variables now have per-stage versions, as well as masses and densities. Per-stage versions MAY return nonsense, because they exactly mimic what KSP shows in the resource tab -- and that is sometimes nonsense. The list of other new variables added got too long for this change list, there's an unholy bloody lot.
* B9 cockpits got the full prop replacement treatment.
* Orbital Orb internal got an RPM-based patch in this version.
* Bundled ModuleManager version updated to 1.5.6.
* Patch files for internals rewritten to take advantage of ModuleManager wildcard functionality and cover mod capsules that use stock internals automatically.

For prior changes, see [[Changes in previous versions]].