Beyond the major piece of this kit, the monitor itself, the plugin also contains a few other helpful modules to make creating a detailed IVA easier that are in one way or another subtly related to the rest of them. Unless otherwise stated, they're all InternalModules and can't be used for regular parts, they go into prop.cfg.

### InternalCameraTargetHelper

**Problem**: You wish to use an InternalCameraSwitch for docking, now that
you have that nice monitor to help you with aligning. To activate this camera,
you need to doubleclick on something. Unfortunately, doubleclick resets your
target, and you can't doubleclick again to re-target, since the camera
switched to by InternalCameraSwitch won't let you.

**Solution**: Insert `MODULE { name = InternalCameraTargetHelper }` into your
internal.cfg. Problem gone. :) It will keep track of your target and restore it
upon switching the camera in this fashion.

### JSIActionGroupSwitch

This module will attach an IVA prop to an action group so that clicking on the prop will change the state of the action group as well as run an animation on the prop. Handy for making animated switches, but ALCOR also uses it to bring up a targeting reticule on some of the monitors, and you can probably find other uses.

A function is included to enable and disable a light on the internal model, so you can make a light switch -- to get it's state saved in the persistence file, JSIInternalPersistence needs to be in the part configuration file, just like for the monitors. Configuration options:

* **switchTransform** -- name of the transform collider on the switch that will trigger it. Needs to be isTrigger.
* **animationName** -- name of the animation to run. First frame of the animation is the 'off' position and last frame is the 'on' position.
* **reverse** -- true if the animation is to be played backwards, i.e. the "on" position is the first frame.
* **customSpeed** -- A speed multiplier, permitting you to play the animation faster or slower than it normally is. 1 is normal speed and default.
* **actionName** -- name of the action group or custom action. Valid names are: *gear*, *brakes*, *lights*, *rcs*, *sas*, *abort*, *stage*, *custom01*..*custom10*, *intlight*, *dummy*. The dummy action will produce a switch that animates but doesn't do anything, which can be used purely for effect or when the animation is the intended effect. "intlight" action will toggle an internal light source.
* **internalLightName** -- name of the internal light to toggle, if needed. All lights sharing the same name will toggle at once.
* **switchSound** -- An URL (in the KSP sense) of a sound file that will be played whenever the user flicks the switch or presses a button. By default uses a Squad-supplied switch sound (in Squad/Sounds) -- if you wish to disable it, put this variable into the config and keep it empty.
* **switchSoundVolume** -- Volume of the switch sound, defaults to 0.5. 
* **needsElectricCharge** -- Boolean, defaults to true. If the switch toggles an internal light source, it will check for the presence of electric charge on the vessel *(but not consume any)*. If there's no electric charge, internal lights will go out. No such checks will be performed if this variable is false.
  
### JSIPropTextureShift

This module will shift a texture on the prop it is attached to once upon startup.
Initially made to allow to use one model and one texture full of button names to
create lots of individual switches, it can probably have other uses.
Configuration options:

* **transformToShift** -- The name of the transform the texture on which will be shifted.
* **layerToShift** -- Space-separated list of the layers to operate on. "\_MainTex" by default.
* **x**, **y** -- offset to apply to the texture. Must be in texture coordinates, i.e. floats. Notice that it will be added to the offset of the texture already there, which is also in floats. While the more typical situation is to have a separate texture for labels, so it's easier to calculate, adding offset in this fashion permits you to squeeze the labels into the same texture as something else -- it will work as long as they're all arranged in a group.

Once the job is done, the module selfdestructs to save memory and reduce component count, leaving the prop with the shifted texture intact until the next time it's instantiated.

### JSIVariableAnimator

This module will animate a prop according to the results of variable computation,
interpolating the animation given between a minimum and a maximum value according
to the output of a variable. The variables are [[the same as for the RasterPropMonitor|Defined variables]], though keep in mind that you can't use those that are returned as strings.

* **animationName** -- Name of the animation.
* **reverse** -- A boolean. If true, the animation will be reversed.
* **refreshRate** -- Update the state of the prop once this number of frames.
* **scale** -- <*VARIABLE*|*float value*>, <*VARIABLE*|*float value*> -- the first variable or value corresponds to the first frame of the animation, second variable or value corresponds to the last frame. 
* **variableName** -- Name of the driving variable.

For example, to drive a fuel gauge, you give it `scale = 0,FUELMAX` and
`variableName = FUEL`.

#### Threshold mode

Threshold mode of the variable animator module is initiated when the *threshold* parameter is present. In threshold mode, animation does not smoothly interpolate between states, but instead flips instantly between the first and the last frame. Extra configuration parameters available only in threshold mode:

* **threshold** -- \<*minimum*>,\<*maximum*> -- If this parameter is present, threshold mode is enabled. The variable is scaled in between the minimum (0) and maximum (1) of the scale. If it falls within the range given as the threshold after that, the animation is immediately flipped to the end and the alarm, if any, is triggered. Otherwise, it's kept at start.
* **alarmSound** -- A sound URL. If present, this sound will start playing when the threshold is entered.
* **alarmSoundVolume** -- Sound volume. Defaults to 0.5.
* **alarmSoundLooping** -- A boolean. True if the alarm should loop when it's triggered. Defaults to false.
* **alarmShutdownButton** -- The name of a collider clicking which with a mouse will stop the sound alarm. Stopping the sound will have no effect on the state of the animation. If the variable isn't present, there will be no way to stop the alarm.

For example, this will create a "low fuel" alarm light that will engage when you drop to 10% of total fuel capacity and play a looping alarm sound, which will be stopped when the user clicks it:

	MODULE 
	{
		name = JSIVariableAnimator
		animationName = LightThatButton
		variableName = FUEL
		scale = 0,FUELMAX
		threshold = 0.0,0.1
		alarmSound = MyPropLocation/AnnoyingSound
		alarmSoundLoop = true
		alarmShutdownButton = FuelButtonCollider
	}

### JSIExternalCameraSelector

It may often be desirable to provide the user with an option to place a camera elsewhere on the vessel, but then you have to provide a part for it, since cameras require a named transform to work from. If you want to have a lot of cameras, as many people seem to prefer, it would require creating lots of parts with individual models, which feels like kind of a waste. This *PartModule* permits the user to switch the camera ID between a set of predefined names by right-clicking the camera part itself. The selected IDs will persist.

To work, the module requires the camera object to have a named transform which has a child transform. The name of the child transform does not matter, as it is getting renamed as soon as the vessel loads, but you probably want it's orientation to be the same as that of the parent transform, otherwise the camera might end up pointing not where you expect. Configuration:

* **cameraContainer** -- Name of the parent transform that has a child transform that will be the actual camera transform.
* **cameraIDPrefix** -- Defaults to "ExtCam"
* **maximum** -- Maximum camera ID the user will be permitted, defaults to 8.

The generated camera names will have the form *\<cameraIDPrefix>\<number>*, camera numbering starts with 1, so on the first launch of the vessel the camera will by default be named "ExtCam1" and allow switching all the way up to "ExtCam8". You probably want to have your own name prefix. At the moment, one cannot select a camera name during vessel construction, but I'll see what I can do about it later.

In editor, the part with this module enabled will display a light cone indicating the general direction of what it will be seeing, with the default field of view angle of 60 degrees. Pressing space in editor while the mouse pointer is over the camera will increment it's ID by one, allowing the user to preselect camera IDs while building. Holding down U *(or whatever the light toggle button is mapped to)* will display the field of view of all cameras at once. You might want to put this information into the part description.

### JSIInternalBackgroundNoise

This module will attach a looping sound to the IVA, which will play a background looping noise. It's an InternalModule and it goes into *internal.cfg*

* **soundURL** -- URL of the sound loop to play. Beware of using loops that are too big, as all such sounds are kept in memory.
* **soundVolume** -- Volume to play the background sound at. Defaults to 0.1.

### JSIVariableLabel

This module is appropriate to use when you need to display a variable somewhere, but a full RasterPropMonitor is overkill. It permits you to use all the variable processing features of RasterPropMonitor while displaying the text the same way the stock InternalSpeed module does it. The inherent drawback of the method is that you can only use the same font that InternalSpeed does, you can't supply your own. On the plus side, you can easily change the color of the text that will be printed, and it's nowhere as resource intensive as a full RPM. Configuration:

* **labelText** -- The text to be printed and processed. Obeys the same rules as the text given directly in prop.cfg, i.e. **{** and **}** must be replaced with **<=** and **=>** respectively, but supports color tags in the `[#rrggbbaa]` format. By default, the text is printed in white, i.e. `[#ffffffff]`.
* **transformName** -- The name of the transform the text will be attached to. The transform needs to be a Unity collider oriented Z- away from the surface the text is to be visible on and X+ to the right.
* **fontSize** -- The size of the font. Defaults to 0.008, and is measured in somewhat bizarre units.
* **refreshRate** -- How often the text will be recomputed.