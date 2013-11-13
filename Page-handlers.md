Page handlers are the recommended way to drive a PropMonitor from a foreign plugin, if only because it's what I'm probably going to use myself if I decide to make an onscreen menu. It has the advantage of letting you make use of the variable processing and you don't need to copy a page of boilerplate either -- instead, you just need an InternalModule with a method that returns a string. That's it. To use one, configure the prop like this:

    page1 = ExamplePageHandler,ExamplePage

Then make the prop load your module:

    MODULE {
        name = ExamplePageHandler
    }

With that configuration, RasterPropMonitorGenerator will look inside the prop for a module named "ExamplePageHandler" and attempt to delegate a function call to it's "ExamplePage" method. That method must return a string and take no parameters.

The return string is the entire screen with Environment.NewLine marking the line breaks, and it will be processed exactly like RasterPropMonitorGenerator's own page definition file. Anything that doesn't fit into the screen will be smoothly ignored. 

[An example page handler is included and fully commented.](https://github.com/Mihara/RasterPropMonitor/blob/master/ExamplePageHandler.cs)

## Builtin page handlers

The package comes with built-in page handlers to do things you can't do with page definition files:

### JSIFlightLog

This page handler will print the flight log -- the one you see when you press F3 in flight -- to a screen in real time. There are no options to scroll up, and it's pretty basic, but it might spice up your IVA. Configuration options:

* **screenWidth** -- Width of the screen in letters.
* **screenHeight** -- Height of the screen in lines.
* **pageTitle** -- If this option is present, this line will become the page title of the screen, i.e. will be printed on top. Variable processing still applies to it, although if you wish to use curly brackets, *(which you will need to do if you want to use variables)* you need to replace them just like you would replace them when writing a page definition in a prop config file.

The method that returns the page is named ShowLog, i.e. to add it to a page, you need to write `page1 = JSIFlightLog,ShowLog`.
