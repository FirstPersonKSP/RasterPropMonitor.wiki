### RasterPropMonitor v0.14-dev

#### Bugs fixed
* JSIHeadsUpDisplay computed pitch upside down.
* Shader in JSIHeadsUpDisplay changed so the ladder will now render correctly on transparent screens.
* Radial markers on JSIPrimaryFlightDisplay were backwards. Why do people only notice this now?
* Numerous problems in stock and mod IVA patches fixed. *(sigh)*
* Hauling kerbals in IVA-less pods beside RPM-based pods should no longer cause breakage.

#### New features
* Sam Hall's Mk2 cockpit got the full prop replacement treatment. If it is installed as distributed, the patch will be automatically used, otherwise you will get the usual Generic Space with props.
* Certain plane cockpits now have a special transparent HUD prop.
* Numerous improvements to JSIOrbitDisplay.
* Custom formatters now support ;-splitting (somewhat).
* Courtesy of MOARdV, JSISwitchableVariableLabel permits you to have a VariableLabel-style prop that cycles between multiple display strings based on button clicks.
* JSIInternalEVAHatch can now play an animation of the hatch opening.
* Action handler API permits JSIActionGroupSwitch actions to be defined in foreign plugins. Thanks to this, the MechJeb control buttons in ALCOR will now work. :)
* JSIActionGroupSwitch can now also animate things on the pod exterior. BobCat wanted this one.
* So can JSIVariableAnimator, for completeness. Now you can have your pod lit up if it has electric charge, or something of the sort.
* JSIVariableAnimator can now also animate texture offset and scale.
* JSISCANsatRPM will now draw maneuver nodes, post-node projected orbits, and ascending/descending nodes.
* JSIVariableGraph can now have graphs with adaptive vertical scale.
* Variable handler API now permits other modules to provide variables. This is the first step towards mathematical expressions in variables, by the way.
* MASSPROPELLANT and MASSPROPELLANTSTAGE will give you the masses of propellant resources only. Consequently, very, very rough delta V calculation is available in DELTAV and DELTAVSTAGE variables. Due to the variable handler API, this calculation magically becomes about as precise as they get if you have MechJeb installed on the vessel.
* AGSTATE group of variables returns the state of action group toggles.
* TARGETISVESSELORPORT, TERRAINDELTA.
* Resource variables now have a DELTA qualifier. Also a DELTAINV qualifier in case you prefer resource drain to be a negative value.

For prior changes, see [[Changes in previous versions]].