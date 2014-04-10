### RasterPropMonitor v0.15-dev

#### Known issues in this version

* There is still no way to arm and disarm the grappling claw from IVA. There will be in the future, but in the meantime you can use action group buttons.
* Cameras in grappling claws can display the insides of the objects they grapple.

#### Bugs fixed

* Variables that have been deprecated and undocumented since version 0.10 have been completely removed.
* TARGETDISTANCEZ would be negative if the target was in front of the ship and positive if it was behind. The sign on that was flipped to get it to make more sense.
* LONGITUDETGT actually returned latitude.
* Looping alarm sounds did not actually work.
* STAGEREADY accounts for manual stage locking/disabling.
* JSIActionGroupSwitch's "stage" feature likewise checks to see if staging is locked.
* Fixed a bug where showing JSIOrbitalDisplay and JSIHUD at the same time would show incorrect colors for the HUD textures.
* Fixed a bug where the prograde icon in the JSIHeadsUpDisplay pitch ladder was drawn upside down.
* Fixed a bug where the prograde icons in JSIHUD were invisible if drawn on a transparent prop (like a HUD).
* Time formatter now observes the KERBIN_TIME system settings. If the system says your day is 6 hours long and year is 426 days long, so will your monitors. For your convenience, a variable named ISONKERBINTIME will return 1 if the game is set to use Kerbin time.
* Courtesy of angavrilov, closest approach calculations now correctly work with landed vessels.
* Courtesy of angavrilov, SCANsatRPM now correctly plots post-node trajectory.

#### New features

* The new grappling claws had cameras installed in them, available just as docking port cameras are, and are otherwise supported in the targeting menu. ISCLAWREFERENCE variable tells you if the current reference point is a claw, ISREMOTEREFERENCE tells you if the current reference port is not a pod.
* Claws can be disengaged from the targeting menu just like docking ports. They can't be armed or otherwise controlled from the menu just yet.
* The Target Menu can now select asteroids that are being tracked under the Space Objects menu item.
* The needsElectricCharge option in JSIActionGroupSwitch is now applicable to all actions.
* A new option in handler configuration now lets you write background and page handlers which are aware of each other.
* textOverlay option in page definition can now overlay a static text print over other sources of text, like a page handler, allowing you to make button hints on screen with text.
* By popular request, you can now disable taking the screenshots of individual monitors by setting *doScreenshots* option in their configuration to false.
* By popular request, most of the informational logging can be turned off.
* JSIVariableAnimator can now also scale props.
* JSIExternalCameraSelector has a configuration option that disables the light cone automatically turning on when it's picked up.
* JSIOrbitDisplay now makes better decisions on what to display, making it more useful.
* JSIOrbitDisplay will now draw the orbits and positions of all celestial bodies orbiting the body that the vessel is orbiting (for instance, the Mun and Minmus when the ship orbits Kerbin).
* JSISteerableCamera supports multiple cameras (selected with the new nextCamera and prevCamera config parameters).  JSISteerableCamera now also has a seekHome config parameter.  When the button associated with this parameter is pressed, the currently-displayed camera returns to its initial position (pitch and yaw are set to 0).
* MechJebRPM new buttons: Force Roll 0, Force Roll +90, Force Roll 180, and Force Roll -90.  Landing Guidance (Land at Target / Land Somewhere) and Docking Autopilot are both in the MJRPM page handler.  A Rendezvous Autopilot button exists, but it requires a MechJeb update to function.
* JSIHeadsUpDisplay now displays a prograde icon on the heading bar and the pitch ladder to represent slip and angle-of-attack.
* Stage locking can now be done using RPM with JSIInternalRPMButtons.ButtonStageLock().
* And the speed display mode (ORB / SRF / TGT) can be changed with JSIInternalRPMButtons.ButtonSpeedMode().
* The prograde icon in the JSIHeadsUpDisplay heading strip can be suppressed with `showHeadingBarPrograde = false`.
* Added NEXTAPSIS, TIMETONEXTAPSIS, and NEXTAPSISTYPE variables.
* Added JSIOdometer, which emulates a mechanical odometer to display numerical values in either raw numeric format (8 digits + sign), SI format (3.3 precision plus an SI prefix), or HHH:MM:SS time format.

For prior changes, see [[Changes in previous versions]].