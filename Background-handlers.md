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

The method in question is passed the [RenderTexture](http://docs.unity3d.com/Documentation/ScriptReference/RenderTexture.html) of the screen as it's only parameter, and must return a bool value. It can then draw on that texture, with whatever text is defined for the page being printed over the results afterwards. Upon successful completion it must return true. If it returns false, the page will be cleared to emptyColor.

Notice that this happens before any matrix operations on the RenderTexture are performed, so it's the author's responsibility to GL.PushMatrix, GL.PopMatrix and otherwise set it up for whatever they plan to draw on it.