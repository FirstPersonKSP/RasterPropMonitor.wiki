
### RasterPropMonitor 0.7

#### Bug fixes
* Bug introduced in 0.6 which caused RPM to be unable to use page text defined in prop.cfg fixed. Who'd have thought that the exception KSP throws when a file isn't found is not FileNotFound, but something else entirely!
* More issues with SI prefix formatter caught. If anyone's up to getting this right, I'd love patches, because right now it's a fairly crude hack of a function originally taken from MechJeb and not actually meant to fit specific numbers of characters. I can't get it to mess up display alignment anymore, but it doesn't behave completely true to spec either.
* Stage switch in JSIActionGroupSwitch now actually activates the next stage as it was meant to.
Parts with no physical significance still had their mass computed, which is kinda wrong.
* Package of the monitors fitted into the stock pods now uses JSIExternalCameraSelector to let you select which of the available docking ports is going to be your camera -- so you can switch between cameras inside ports as desired, though not from the inside. Duh, I've been using the wrong transform for it. 
* InternalCameraTargetHelper did not account for the fact that when you switch back from a window view by doubleclicking, your target also gets lost.

#### New features
* The biggest addition to the package is the JSIPrimaryFlightDisplay background handler module, which is exactly what it sounds like -- an overcomplicated building block for a page that can replace the stock navball with something flatter, because a 3D navball in a 3D world is obviously not high tech enough looking. So we render a 3D navball to a 2D plane to display on a 2D screen in a 3D world to heighten your immersion. Like the Enhanced Navball *(where many of the ideas and a little code comes from)* it displays more directional markers than the stock ball. This example package does not enable it on it's screens, as all of them remain side by side with the stock navball. But you can uncomment the lines in the prop.cfg to take a look at it with my really rough placeholder textures... For a properly polished example, you will want to see ALCOR.
* There are now variables for time to ascending and descending node with target. Also equivalent airspeed. And an altitude measurement that takes your landing legs into account. There's probably a few more miscellaneous variables I forget.
* There's a considerable block of new variables to support addressing all the ModularFuels resources by name. And Kethane. And life support resources.
* Another block of new variables pertaining to input state lets you create a moving joystick using JSIVariableAnimator, or at least should.
* Monitor can now beep or make other sounds when buttons are pressed. So do switches and buttons made using JSIActionGroupSwitch. Sounds come from the prop itself.
* JSIVariableAnimator now includes options specifically meant for alarm lights which sound an alarm. (Which you can turn off, of course.)
* Speaking of sounds, there is now a JSIInternalBackgroundNoise module which can play a background hum for your IVA.
* Lots of API improvements. Page and background handlers can now subscribe to notifications of when their page becomes active or inactive. They can also subscribe to button clicks from non-page buttons, so making a menu becomes considerably easier. You can also make one instance of a module handle multiple pages, or serve as both a background and a page handler, so it's easier to make a complex system of pages act in concert.
* The example prop is updated to make use of some of the new features. 

### RasterPropMonitor 0.6

#### Bug fixes 

* Format specifiers for SI prefixes had a few bugs which were fixed, and now behave mostly as advertised. 

#### New features
* Syntax of prop.cfg files has been significantly changed, so if you customized anything in this package, you might have to do some fixing -- see the wickied documentation. This is very much worth it though, because the upsides of that change are...
* You can now have an unlimited number of pages per prop. Well, it'll crash at around 2.1 billion, but I think you'll run out of memory well before that.
* Page handlers now no longer need to be loaded as separate modules, RPM will take care of loading them by itself and passing them module configuration.
* The notion of a camera takes a step back, and now there's a more generalized notion of a page background -- which can be a camera, but it can be something else instead. Which permits such a nicety as a Background Handler plugin. Which permits me to make a Primary Flight Display, which is in the works for the next version(s), because I have finally figured out how to draw something rotated on a RenderTexture.
* But right now, you can assign a texture to be a page background already, which I'm sure you can find useful.
* In other news, JSIExternalCameraSelector PartModule is introduced to permit one to have a large array of external cameras without actually creating multiple unique parts and cluttering the part list. Amusingly, while it works on stock docking ports, the resulting cameras are facing the opposite direction of what you need...

### RasterPropMonitor 0.5

#### Bug fixes
* The only bug actually reported so far fixed, if you want your currently selected page to persist between vessel switches, you need to have MODULE { name = JSIInternalPersistence } on your pod part. It'll keep working if that module is not present, but obviously, won't remember active pages.

#### New features
* The new JSIVariableAnimator module lets you create animated gauge props *(or any other kind of props with animations on them)* driven by the same variables as the RasterPropMonitorGenerator uses -- still using one calculator per pod, even.
* String.Format is extended by a special format specifier that lets you turn 802975628m into 802Mm right in the page definition file, which should make data displays considerably neater. I'll probably also make the degree/minute/second coordinates formatter and kerbal time formatter into format specifiers later, which will also involve some rewriting of page definitions, but make things much more flexible.
* Page handler mechanism. It is now possible to create your own plugins that can generate page data during execution in whichever way you please, while the pages are still processed through the same variable substitution system. This lets you do things like creating an onscreen menu in quite a trivial fashion. This might also be the way to hook kOS into the whole thing... I'm not up to doing an actual keyboard with buttons you have to click to make your kerbals type in kOS scripts, but if you want to, this is what I can do from my end to make it easier for you.
* Lots and lots and lots of minor refactoring all over the place, some of which might result in marginal speed improvements, but I doubt it.
