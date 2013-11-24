Background handlers are very much like [[Page handlers]], but instead of a batch of text, they produce backgrounds for pages:

			PAGE
			{
				button = ThatButtonTransform
				text = some text.
				BACKGROUNDHANDLER
				{
					name = YourModuleName
					method = TheMethodToCall
				}
			}

The method in question is passed the [RenderTexture](http://docs.unity3d.com/Documentation/ScriptReference/RenderTexture.html) of the screen as it's only parameter, and must return a bool value. It can then draw on that texture, with whatever text is defined for the page being printed over the results afterwards. Upon successful completion it must return true. If it returns false, the page will be cleared to emptyColor. Whether it returns true or false has no bearing on what will get printed.

Notice that this happens before any matrix operations on the RenderTexture are performed, so it's the author's responsibility to GL.PushMatrix, GL.PopMatrix and otherwise set it up for whatever they plan to draw on it.

The same optional parameters as for Page Handlers regarding pageActiveMethod and buttonClickMethod as well as the multiHandler are also available. Notice that one page can have both a page handler and a background handler, and in case of a buttonClickMethod and pageActiveMethod, both handlers will receive the method call, unless you pointed those parameters to the same method on the same instance of your module. Notice also that while the same plugin can be both a page handler and a background handler, two separate copies will be loaded in the same page unless the multiHandler option is used.

## Builtin background handlers

So far there's only one, and it's kind of messy, but...

### JSIPrimaryFlightDisplay

This background handler might be used to construct a Primary Flight Display, which is *mostly* a flat representation of the stock navball with extra bells and whistles. This is accomplished by placing a real model into the scene and taking pictures of it with a camera, which involved far more dirty hacks than I would like, but looks very neat. Configuration is like this:

* **drawingLayer** -- There is considerable confusion about which Unity object layers are available to safely use in KSP for a purpose like this. Apparently, 17 is unoccupied, so this is the default. Altering it to something else can produce amusing results or actually be an improvement.
* **horizonTexture** -- The texture URL for the actual navball. Required parameter.
* **navBallModel** -- The model URL for the actual navball. Required parameter. You want it to be mapped in such a way that the point marking 0,0,0 on the ball is the one you see if you look from a camera positioned in Z+ direction. You also want it to have a radius of 0.5 units, but how exactly to map a texture is entirely up to you.
* **ballIsEmissive** -- Boolean, defaults to false. In the default case, the ball will be rendered using KSP/Unlit shader, in case this variable is true, KSP/Emissive/Diffuse will be used instead and the texture you supply will be used for both texture layers. Unlit looks slightly better, but Emissive/Diffuse is more resilient to the ball catching IVA spotlights.
* **staticOverlay** -- The texture URL for static overlay elements of the navball assembly -- the 'plane' in the middle and other things. Will be mapped onto a generated square 2x2 units above the center of the navball.
* **screenAspect** -- The width of the screen divided by it's height. Defaults to 1.35 for historical reasons.
* **backgroundColor** -- The background color of the screen. Defaults to black, but if you want a clear screen you might want to try 0,0,0,0 instead.
* **ballOpacity** -- The opacity of the ball image. Defaults to 0.8, 1 being the highest.
* **ballColor** -- Tint color for the ball image, defaults to white.
* **markerScale** -- Size of individual markers in units, or rather, distance from the center to the edge. Defaults to 0.1, i.e. 1/10th of the ball's diameter.
* **progradeColor**, **maneuverColor**, **targetColor**, **normalColor**, **radialColor** -- Colors of the respective markers. Since marker alpha color is used to enable ghosting, alpha in these colors will be ignored.
* **headingBar** -- Texture URL of the heading bar, i.e. compass. You want it to be a long, thin horizontal ribbon that loops, starts at 0 degrees and covers the entire 360.
* **headingBarPosition** -- x,y,width,height of the heading bar, in units.
* **headingSpan** -- How much of the heading texture should be visible on the heading bar at any given time. Defaults to 0.25.
* **headingAboveOverlay** -- If set to true, heading bar will be drawn above the overlay texture, otherwise below.
* **cameraSpan** -- How much of the entire assembly the camera will see. Defaults to 1, i.e. one unit up from zero and one unit down.
* **cameraShift** -- How far offset from the center of the ball the camera should be, a 2-dimensional vector. Moving the camera to -1,0 will mean the assembly shifts half of the screen's height to the right.

Ooof, I'm not touching quaternions for at least a month after this one.