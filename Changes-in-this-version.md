### RasterPropMonitor v0.11

#### Known issues

* JSISCANSatRPM does not actually work, for the simple reason that SCANsat itself does not yet function in 0.23 due to changes in science module interfaces. There is little I can do to fix that except fix SCANsat myself, which I'm not going to attempt just yet. There is no guarantee that the next version of SCANsat will not require a rebuild, mind you.
* Many of the new features are not adequately tested just yet. I anticipate having to do a maintenance release when SCANsat is updated, though...

#### Bugs fixed
* A massive, ancient bug which resulted in color values never being actually read from config files has been uncovered and squashed. Why am I only learning about this now?... Well, since I had to fix that, might as well declare that from now on, colors are to be given in the much easier to read format where individual color values range from 0 to 255 instead of 0 to 1 -- it didn't work properly before anyway.
* Icons in JSISCANsatRPM will no longer have the washed-out overbright colors.
* Despite all precautions, targeting the Sun would still produce nonsensical results and log spam because it has no orbit. Fixed.
* Failure to specify any noSignalTextureURL could cause the monitor to fail to load. Fixed. Until the release of 0.11, please make sure the option is present in the config file and empty even if you don't want to use a noSignalTextureURL;
* Incorrectly giving the name of a button transform will not cause log spam obscuring the real problem. Now it will just output an error message in the log and continue on it's merry way with a non-working button. Time will tell if that's a better way to deal with what actually is a fatal error that should cause the entire program to quit.
* Trying to print a character that isn't present in the font will no longer cause log spam either, instead producing a warning only once.
* Turns out, the position of prograde/retrograde markers is supposed to be dependent on speed display modes, which JSIPrimaryFlightDisplay previously did not handle at all. In "Target" speed display mode, prograde and retrograde markers point at what MechJeb calls "TGT+" and "TGT-" respectively. This necessitated introducing a button to switch display modes and a SPEEDDISPLAYMODE variable to show the current mode. Strangely, markers on PFD correspond nicely to MechJeb's directions, but are off from what the stock IVA navball shows when the reference part is not itself, but from that I conclude that the stock IVA navball doesn't expect the reference part could be something other than the pod. *(The sun's light source certainly doesn't either!)* If you have previously used JSIPrimaryFlightDisplay to make your own navball page, please check the manual for changes.
* JSIFlightLog gave no indication that the log is empty when it actually was, which confused users. Fixed.

#### New features
* All buttons can now be located on any other prop in the pod, not just the same prop the module lives in. They can even be located on the internal model itself. One button can now be used to trigger any number of things simultaneously. If you wanted to make an Enterprise display with a control pad located by the captain's seat, you have the tools now.
* JSITargetMenu now has a submenu that lets you select the reference point of your vessel, as if you clicked "control from here" on it while you're still in IVA. *(Going IVA normally makes the pod you're in the reference point.)* That's the last missing piece for docking without ever poking your nose out of IVA. An annoying side effect is that the sun shines from the wrong direction when you do that -- I'll see what I can do about manually moving the sun later. *(Well, I know I can turn it off...)*
* JSIVariableGraph background handler lets you draw pretty graphs of variables changing over time, with certain limitations.
* Courtesy of MOARdV, JSISteerableCamera background handler lets you make a camera that doesn't just zoom in and out but can also yaw and pitch, and MechJebRPM page handler will give you a menu that lets you control SmartASS and execute maneuver nodes from the comfort of your cozy IVA.
* A useful side effect of that is that now handler modules can also take action not only on when buttons are pressed, but also when they are released.
* Color tags now permit you to omit the alpha value, in which case it will be assumed to be maximum -- that's less of a mouthful to type.
* The introduction of 'nudge tags' allows you to shift symbols by specific number of pixels, which may be important when adjusting them to fit a graphical background.
* There are now tags for superscript and subscript, which do exactly what you would expect. It doesn't look particularly good, but should suffice for things like "m/s²"
* JSIVariablePageTextSwitcher page handler permits you to select between two different page definition files based on the value of a variable, which can take away some of the pain involving particularly complex screens which exist in one of two states.
* A side effect of the above is that in JSIVariableAnimator, "variableName" can also be a fixed number if you like.
* New variables SPEEDDISPLAYMODE and SELECTEDSPEED *(to make the PFD more closely match the capabilities of the stock navball)* and TARGETANGLEDEV *(look at the target screen in the example prop and you'll see how this can be used)*.
* Switches made with JSIActionGroupSwitch are no longer required to be animated.
* DLL files of the package will now detect being installed into incorrect locations and complain bitterly.
* Because more than a few users were confused about which external camera to use when and how to configure that, the MFD in the package now has buttons configured both for the cameras it embeds into the docking ports and ASET ALCOR external cameras.
* JSIExternalCameraSelector now runs mostly on tweakables.
* Patches to make the GenericSpace cockpits actually usable, courtesy of therealcrow, are now included.
* Patches to support more mod docking ports as cameras, courtesy of therealcrow, are now included.

For prior changes, see [[Changes in previous versions]].

See also [PLANS](https://github.com/Mihara/RasterPropMonitor/blob/master/PLANS.md).