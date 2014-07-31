### RasterPropMonitor v0.19-dev

#### Bugs fixed:

* In certain cases, when used with transparent pods, RPM monitors could report initialization errors in editor, even though they work fine in flight. That's because some things they need simply don't exist before they go to flight, and as such, generate errors while in the editor. A few of such problems were caught and fixed.
* JSISwitchableVariableLabel would trigger a spurious configuration error warning if the label has no text.

For prior changes, see [[Changes in previous versions]].
