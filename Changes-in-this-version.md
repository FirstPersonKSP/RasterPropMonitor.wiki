### RasterPropMonitor v0.14-dev

#### Bugs fixed
* JSIHeadsUpDisplay computed pitch upside down.

#### New features
* Sam Hall's Mk2 cockpit got the full prop replacement treatment. If it is installed as distributed, the patch will be automatically used, otherwise you will get the usual Generic Space with props.
* Custom formatters now support ;-splitting (somewhat).
* AGSTATE group of variables returns the state of action group toggles.
* Resource variables now have a DELTA qualifier. Also a DELTAINV qualifier in case you prefer resource drain to be a negative value.
* MASSPROPELLANT and MASSPROPELLANTSTAGE will give you the masses of propellant resources only. Consequently, very, very rough delta V calculation is available in DELTAV and DELTAVSTAGE variables.

For prior changes, see [[Changes in previous versions]].