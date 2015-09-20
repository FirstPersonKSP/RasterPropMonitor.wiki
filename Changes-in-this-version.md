### RasterPropMonitor v0.22.2

For KSP 1.0.4.

#### Supported Mod Versions
RasterPropMonitor integrates with the following mods, providing additional control and information options when these mods are available.  None of these mods are required - they simply provide additional IVA control or information options.  Versions indicate the version of the mod that RPM was tested against.

* [Docking Port Alignment Indicator](http://forum.kerbalspaceprogram.com/threads/43901) v6.2
* [Ferram Aerospace Research](http://forum.kerbalspaceprogram.com/threads/20451) v0.15.4.1
* [MechJeb](http://forum.kerbalspaceprogram.com/threads/124336) v2.5.3
* [RealChute](http://forum.kerbalspaceprogram.com/threads/57988) v1.3.2.3

#### Fixes
* Initialization errors after undocking in certain circumstances have been fixed.  Issue #345.

#### Known Issues
* Some flavors of Linux 64-bit choke on a couple of the DDS images in this package. Issue #298.

### Upcoming Changes in RasterPropMonitor v0.23.0

#### Fixes
* The HUD ladder texture and navball texture have been resized to help with some video card / driver combinations that do not like their dimensions.  Appears to resolve Issue #298 and Issue #355.

#### New Features
* JSIKAC (see [[Action handlers]]) provides access to some Kerbal Alarm Clock information (specifically, information on the current vessel's alarm count and next alarm).  Issue #144.
* JSIRadar (see [[Part modules]]) is a new PartModule that will automatically target vessels.  There are many options to tune the behavior (range, scan angle, and optional rules for maintaining target lock).  Issue #336.
* JSIInternalRPMButtons (see [[Action handlers]]) `DockUndock` and `DockDetach` allow a button / switch to undock or release something attached to a docking port.  `DockDocked`, `DockAttached`, and `DockReady` provide status.  `RadarEnable` and `RadarEnableState` provide RPM control over JSIRadar modules.  Issue #336.
* JSIMechJeb (see [[Action handlers]]) can now enable spaceplane guidance autoland and hold altitude/heading.  It is also able to provide the current target altitude and heading, as well as glideslope, and it can provide a simple yes/no response to whether the aircraft is within 500 meters of the target altitude.
* [[Triggered Events]] can be defined to cause RPM to trigger events automatically when proper conditions are met.  Issue #321.
* JSIVariablePageTextSwitcher (see [[Page handlers]]) now supports multiple pages with separate conditions on each.  Issue #344.
* [[Custom variables]] that can do math operations on multiple defined variables (add, subtract, multiply, divide, max, and min), as well as a couple of predefined constants to convert meters to feet and m/s to knots.  Issue #353.
* Waypoint navigation markers appear on the Primary Flight Display (MFD NavBall).  Issue #152.
* New variables `LIFT`, `DRAG`, `LIFTACCEL`, and `DRAGACCEL` report the lift and drag forces in kN and m/s^2.  These values use stock computations, so they're probably wrong in FAR.
* Transparent pods now have a button on the part menu (right-click menu) in the VAB and during flight to control whether the pod IVA is always drawn, never drawn, or drawn when it is the active craft.  Issue #361.  Courtesy JPLRepo.

#### Miscellaneous
* MFD button configs have been updated for new SCANsat v14.2 features, courtesy DMagic.  These will not affect the stock MFDs, but it provides a reference if you're going to add SCANsat to a different MFD.
* Many, many internal changes.  Of note for modders writing plugins that interface with RPM, you no longer need a PersistenceAccessor to call ProcessVariable().

#### Known Issues
* None

For prior changes, see [[Changes in previous versions]].

