There is a minimal config file for RasterPropMonitor.  If everything was installed correctly, it is in JSI/RasterPropMonitor/Plugins/rpm-config.cfg.

The config file provides two options:

* **DebugLogging** - defaults to false; used to enable extensive logging of RasterPropMonitor data (mostly at initialization).
* **ShowCallCount** -- defaults to false; when enabled, RPM will keep track of how many times each variable is queried, and how many FixedUpdate calls take place during a session.  When you exit Flight (back to the space center, not insta-quitting to the desktop), a sorted list of those calls is written to the log file, with the most heavily used variable listed last.  These results are primarily of interest to IVA developers to see if they're overdoing the number of calls (which can cause lag).  If `DebugLogging` is set to false, `ShowCallCount` is set to false.

When requesting support, you should change `DebugLogging` to true before reproducing the problem.

If, for some reason, there is more than one config file found in the GameData directory, RPM will note that.  It will only look at the first config file it finds.

The full config file looks like this:
```
RasterPropMonitorSettings
{
	DebugLogging = True
	ShowCallCount = False
}
```
