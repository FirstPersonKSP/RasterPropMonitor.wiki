### RasterPropMonitor v0.18.2

This is a bugfix point release to take care of problems that cropped up after all the changes introduced by KSP 0.24+

#### Some warnings for the users:

* ModuleManager 2.2.0 appears to work incorrectly in situations where multiple copies and multiple versions are present on the system. It didn't before, but now it's pretty clear that is the case.
* At least half the problems reported result from stray files left over from previous installations, including in particular multiple copies of MechJebRPM.dll *(there should only be one, in JSI/RasterPropMonitor/Plugins)* and stray copies of SCANsatRPM.dll *(these shouldn't exist at all)*

#### Bugs fixed:

* In certain cases, when used with transparent pods, RPM monitors could report initialization errors in editor, even though they work fine in flight. That's because some things they need simply don't exist before they go to flight, and as such, generate errors while in the editor. A few of such problems were caught and fixed.
* JSISwitchableVariableLabel would trigger a spurious configuration error warning if the label has no text.
* The ModuleManager patch to install the RPM-ified Mk1 pod IVA into every pod would also install it into the DERP lifeboat, where it would spam the user with error messages asking where's the IVA when the pod is not inflated. An exception has been added. Thanks to Kaa253 for catching this.

#### New features

* Not much of a feature, but thanks to ArcFurnace, the Basic MFD now has more data on the PFD screen, because it's a good idea.

For prior changes, see [[Changes in previous versions]].
