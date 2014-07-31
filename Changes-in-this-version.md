### RasterPropMonitor v0.19-dev

#### Bugs fixed:

* In certain cases, when used with transparent pods, RPM monitors could report initialization errors in editor, even though they work fine in flight. That's because some things they need simply don't exist before they go to flight, and as such, generate errors while in the editor. A few of such problems were caught and fixed.
* JSISwitchableVariableLabel would trigger a spurious configuration error warning if the label has no text.
* The ModuleManager patch to install the RPM-ified Mk1 pod IVA into every pod would also install it into the DERP lifeboat, where it would spam the user with error messages asking where's the IVA when the pod is not inflated. An exception has been added. Thanks to Kaa253 for catching this.

For prior changes, see [[Changes in previous versions]].
