### RasterPropMonitor v0.19-dev

#### Bugs fixed:

* It was possible to hear an alarm sound while out of IVA by going out of IVA while it is playing. Now, if you do that, the volume of the alarm sound is reduced to zero, so that you don't hear it, but when you come back, it won't attempt to continue playing from the same position it had when you left.
* Transparent pods had a chance to misplace the portraits of their denizens in certain cases, hopefully this will no longer be the case.
* More advanced error detection should distinguish between cases of being broken by a third party mod killing the startup chain and being incorrectly configured.

For prior changes, see [[Changes in previous versions]].
