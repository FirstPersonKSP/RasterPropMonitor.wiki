Page handlers are the recommended way to drive a PropMonitor from a foreign plugin, if only because it's what I'm probably going to use myself if I decide to make an onscreen menu. It has the advantage of letting you make use of the variable processing and you don't need to copy a page of boilerplate either -- instead, you just need an InternalModule with a method that returns a string. That's it. To use one, configure the prop like this:

    page1 = ExamplePageHandler,ExamplePage

Then make the prop load your module:

    MODULE {
        name = ExamplePageHandler
    }

With that configuration, RasterPropMonitorGenerator will look inside the prop for a module named "ExamplePageHandler" and attempt to delegate a function call to it's "ExamplePage" method. That method must return a string and take no parameters.

The return string is the entire screen with Environment.NewLine marking the line breaks, and it will be processed exactly like RasterPropMonitorGenerator's own page definition file. Anything that doesn't fit into the screen will be smoothly ignored. 

[An example page handler is included and fully commented.](https://github.com/Mihara/RasterPropMonitor/blob/master/ExamplePageHandler.cs)