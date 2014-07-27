### RasterPropMonitor v0.18.1

This is a maintenance release, mostly to get rid of the version compatibility warnings with KSP 0.24.2 *(it worked fine)* and shoehorning in a few bug fixes for certain obscure issues.

#### Bugs fixed:

* It was possible to hear an alarm sound while out of IVA by going out of IVA while it is playing. Now, if you do that, the volume of the alarm sound is reduced to zero, so that you don't hear it, but when you come back, it won't attempt to continue playing from the same position it had when you left.
* Transparent pods had a chance to misplace the portraits of their denizens in certain cases, hopefully this will no longer be the case.
* More advanced error detection should distinguish between cases of being broken by a third party mod killing the startup chain and being incorrectly configured.
* BasicMFD's MODEL {} had incorrect texture URLs in it. They still worked, but they were wrong.

#### New features:

* Not much of a feature, but Junk Systems Inc. now has a flag and will offer contracts in the same manner as the stock agencies do -- please don't blame me when those become silly.
* Monitors within transparent pods will update even when the user is not in IVA, so if they're visible from outside their contents will change.

For prior changes, see [[Changes in previous versions]].
