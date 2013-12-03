These are variables known to RasterPropMonitorComputer, the hidden PartModule that powers much of the internals of this kit, which the components load and attach to the part that houses their IVA as needed -- there is always only one per pod. Whenever this manual refers to variables, these are the ones it means. Over time, the list got very long and now contains something over 150 different values you can display or use to drive a prop.

I am warning you that my understanding of the mathematics involved is practically nonexistent. If any variable isn't what you expect it should be, please detail in what way and if possible, what should I do to fix it. If you feel a useful variable is missing, I'm ready to add it in, provided I don't need to write more than a page of code to acquire it.

## Speeds

* **VERTSPEED** -- Vertical speed in m/s.
* **SURFSPEED** -- Surface speed in m/s.
* **ORBTSPEED** -- Orbital speed in m/s.
* **TRGTSPEED** -- Speed relative to target in m/s.
* **HORZVELOCITY** -- Horizontal component of surface velocity in m/s.
* **TGTRELX**, **TGTRELY**, **TGTRELZ**, -- Components of speed relative to
  target, in m/s.

## Atmosphere-specific
* **EASPEED** -- Equivalent airspeed as per the standard equivalent airspeed equation. I'm told knowing that is very important if you use anything approaching realistic aerodynamics.
* **ATMPRESSURE** -- Current atmospheric pressure.
* **ATMDENSITY** -- Current atmospheric density.
* **DYNAMICPRESSURE** -- Current dynamic pressure.

## Altitudes

* **ALTITUDE** -- Altitude above sea level in meters.
* **RADARALT** -- Altitude above the ground in meters.
* **ALTITUDEBOTTOM** -- Altitude above the ground from the currently lowest point of the ship, i.e. landing legs. Considered equal to RADARALT for all altitudes above 500 meters to save on processing, so direct display of this value is not recommended -- a VariableAnimator toggle light is a better idea.

## Masses

* **MASSDRY** -- Dry mass of the ship, i.e. excluding resources.
* **MASSWET** -- Total mass of the ship.
* **MASSRESOURCES** -- Mass of the resources alone, i.e. wet minus dry.

## Thrust and related parameters

None of these parameters know anything about vectors and orientations, mind.

* **THRUST** -- Total amount of thrust currently produced by the engines.
* **THRUSTMAX** -- Maximum amount of thrust the currently enabled engines
  can produce. 
* **TWR** -- Thrust to weight relative to the body currently being orbited
  calculated from the current throttle level.
* **TWRMAX** -- TWR you would get at full throttle.
* **ACCEL** -- Current acceleration in m/s^2
* **MAXACCEL** -- Maximum acceleration in m/s^2
* **GFORCE** -- G forces being experienced by the vessel in g.
* **REALISP** -- Actual combined ISP of all currently enabled engines.

## State of control inputs

* **THROTTLE** -- Current state of the engine throttle, a number from 0 to 1. All others range from -1 to 1:
* **STICKPITCH**, **STICKROLL**, **STICKYAW** -- Current state of the orientation input.
* **STICKPITCHTRIM**, **STICKROLLTRIM**, **STICKYAWTRIM** -- Current state of orientation trimmers -
* **STICKRCSX**, **STICKRCSY**, **STICKRCSZ** -- Current state of RCS input.

## Maneuver node

* **MNODEEXISTS** -- Returns 1 if a maneuver node exists. -1 otherwise.
* **MNODETIME** -- time until/after the current maneuver node. Due to peculiarities of Kerbal calendar this, as well as other timespans, is returned as a pre-formatted string in the vein of `<sign><number of whole years>:<number of whole days>:<hours>:<minutes>:<seconds>.<10ths of a second>` MNODETIME and TIMETOPE/TARGETTIMETOPE are the only ones that come with a sign.
* **MNODEDV** -- Delta V remaining in the current maneuver node.
* **MNODEBURNTIME** -- A very rough estimation of the expected time required to complete the burn.

## Orbit parameters

* **ORBITMAKESSENSE** -- Returns 1 if your vessel has an orbit to speak of, 
  -1 otherwise.
* **ORBITBODY** -- Name of the body we're orbiting.
* **PERIAPSIS** -- Periapsis of the current orbit in meters.
* **APOAPSIS** -- Periapsis of the current orbit in meters.
* **INCLINATION** -- Inclination of the current orbit in degrees.
* **ECCENTRICITY** -- Eccentricity of the current orbit.
* **ORBPERIOD** -- Period of the current orbit, a formatted timespan.
* **TIMETOAP** -- Time to apoapsis, a formatted timespan.
* **TIMETOPE** -- Time to periapsis, a formatted timespan.

## Time

* **UT** -- Universal time.
* **MET** -- Mission Elapsed Time.

## Names

* **NAME** -- Name of the current vessel.
* **CREW_**<*id*>**_**<**FULL**|**FIRST**|**LAST**|**PRESENT**> -- Names
  of crewmembers. IDs start with 0. I.e. for Jebediah Kerman being the
  only occupant of a capsule, CREW_0_FIRST will produce "Jebediah". An
  empty string if the seat is unoccupied. "PRESENT" qualifier is a number,
  -1 if the seat is empty and 1 if it is occupied.
* **TARGETNAME** -- Name of the target.

## Coordinates

* **LATITUDE** -- Latitude of the vessel in degrees. Negative is south.
* **LONGITUDE** -- Longitude of the vessel in degrees. Negative is west.
* **LATITUDETGT**, **LONGITUDETGT** -- Same as above, but of a target vessel.

These variables produce numeric output. If you wish to format it into degrees, minutes and seconds, use the [DMS formatting options](https://github.com/Mihara/RasterPropMonitor/wiki/Writing-page-definition-files#degrees-minutes-seconds).

## Orientation

* **HEADING**, **PITCH**, **ROLL** -- should be obvious.

## Rendezvous and docking

* **TARGETEXISTS** -- Returns 1 if the target is a vessel, -1 if there's no
  target, and 0 if the target exists but isn't a vessel.
* **TARGETISDOCKINGPORT** -- Returns 1 if the target is a a docking port, -1 if there's no
  target, and 0 if the target exists but isn't a docking port.
* **TARGETISCELESTIAL** -- Returns 1 if the target is a a celestial body, -1 if there's no
  target, and 0 if the target exists but isn't a celestial body.
* **TARGETSITUATION** -- Returns the same as SITUATION but for target, if it's
  a vessel. An empty string otherwise.
* **TARGETORBITBODY** -- The name of the body your target orbits.
* **TARGETALTITUDE** -- The altitude of the target above sea level. -1 if
  there's no target.
* **TARGETDISTANCE** -- Distance to the target in meters. -1 if there's
  no target.
* **TARGETDISTANCEX**, **TARGETDISTANCEY**, **TARGETDISTANCEZ** -- Distance
  to the target separated by axis.
* **RELATIVEINCLINATION** -- Relative inclination of the target orbit. Returns
  -1 if there's no target or if the target orbits a different reference body.
* **TARGETANGLEX**, **TARGETANGLEY**, **TARGETANGLEZ** -- Angles between axes
  of the capsule and a target docking port.
* **TARGETAPOAPSIS**, **TARGETPERIAPSIS**, **TARGETINCLINATION**, 
  **TARGETECCENTRICITY**,  **TARGETORBITALVEL**,  **TARGETIMETOAP**,
  **TARGETORBPERIOD**,  **TARGETTIMETOPE**,  **TARGETTIMETOAP** -- parameters
  of the target's orbit, if one exists. Same considerations as for the
  vessel's own orbital parameters apply.
* **TIMETOANWITHTARGET**/**TIMETODNWITHTARGET** -- Time to ascending/descending node with target.

## Resources

Notice that resource quantities are rounded down to 0.01, because otherwise
they never become properly zero, which hinders the neat formatting features.
If your resource requires a more fine grained measurement, poke me and we'll
talk about it.

* **ELECTRIC**, **ELECTRICMAX** -- Current and maximum quantity of ElectricCharge.
* **FUEL**, **FUELMAX** -- Same for LiquidFuel
* **OXIDIZER**, **OXIDIZERMAX** -- Same for Oxidizer
* **MONOPROP**, **MONOPROPMAX** -- Same for MonoPropellant
* **RSINTAKEAIR**, **RSINTAKEAIRMAX** -- Same for IntakeAir just in case you find a proper good use for it.
* **XENON**, **XENONMAX** -- Same for XenonGas

Some mod resources are also available by name:

* **KETHANE**, **KETHANEMAX** -- obvious.
* **MFLH2**, **MFLH2MAX**, **MFLOX**,	**MFLOXMAX**, **MFN2O4**, **MFN2O4MAX**, **MFMMH**, **MFMMHMAX**, **MFAEROZINE**, **MFAEROZINEMAX**, **MFUDMH**, **MFUDMHMAX**, **MFHYDRAZINE**, **MFHYDRAZINEMAX**, **MFMETHANE**, **MFMETHANEMAX**, **MFNUCLEARFUEL**, **MFNUCLEARFUELMAX**, **MFNUCLEARWASTE**, **MFNUCLEARWASTEMAX**. -- Real Fuels from ModularFuels mod. If you use it, you should easily guess which one is which.
* **LSFOOD**, **LSFOODMAX**, **LSWATER**, **LSWATERMAX**, **LSOXYGEN**, **LSOXYGENMAX**, **LSCO2**, **LSCO2MAX**, **LSWASTE**, **LSWASTEMAX**, **LSWASTEWATER**, **LSWASTEWATERMAX** -- Resource names common to TAC and Ioncross life support systems.
* **ECLSSCO2**, **ECLSSCO2MAX**, **ECLSSO2C**, **ECLSSO2CMAX** -- ECLSS for some reason uses it's own resource names.
* **ABLATIVESHIELD**, **ABLATIVESHIELDMAX** -- Ablative shielding of Deadly Reentry.
* **ISTTHERMALPOWER**, **ISTTHERMALPOWERMAX**, **ISTMEGAJOULES**, **ISTMEGAJOULESMAX**, **ISTANTIMATTER**, **ISTANTIMATTERMAX**, **ISTINTAKEATM**, **ISTINTAKEATMMAX**, **ISTUF4**, **ISTUF4MAX**, **ISTTHF4**, **ISTTHF4**, **ISTACTINIDES**, **ISTACTINIDESMAX**, **ISTDEPLETEDFUEL**, **ISTDEPLETEDFUELMAX**, **ISTSCIENCE**, **ISTSCIENCEMAX**, **ISTVACUUMPLASMA**, **ISTVACUUMPLASMAMAX**, **ISTARGON**, **ISTARGONMAX**, **ISTALIMINIUM**, **ISTALIMINIUMMAX**, **ISTEXOTICMATTER**, **ISTEXOTICMATTERMAX**, **ISTDEUTERIUM**, **ISTDEUTERIUMMAX**, **ISTLITHIUM**, **ISTLITHIUMMAX**, **ISTTRITIUM**, **ISTTRITIUMMAX**, **ISTWASTEHEAT**, **ISTWASTEHEATMAX**, **ISTLQDMETHANE**, **ISTLQDMETHANEMAX** -- KSP Interstellar resources.
* **ELPROCKETPARTS**, **ELPROCKETPARTSMAX**, **ELPMETAL**, **ELPMETALMAX**, **ELPORE**, **ELPOREMAX** -- Extraplanetary Launchpads resources.
* **NFARGON**, **NFARGONMAX**, **NFHYDROGEN**, **NFHYDROGENMAX**, **NFPTFE**, **NFPTFEMAX**, **NFSTOREDCHARGE**, **NFSTOREDCHARGEMAX**, **NFURANIUM**, **NFURANIUMMAX**, **NFDEPLETEDURANIUM**, **NFDEPLETEDURANIUMMAX** -- Near Future pack resources.

So why does everyone need their own kind of uranium...

An alphabetically sorted list of all resources present in the craft is available as well:

* **LISTR_**<*id*>**_**<**NAME**|**VAL**|**MAX**> -- where id's start with 0,
VAL is the current value and MAX is the total storable quantity, so
LISTR_0_NAME is the name of the first resource in an alphabetically
sorted list.

## Planetary reference information

There are two sets of these, for the body currently being orbited (ORBITBODY) and for the body currently being targeted, if any (TARGETBODY). The latter set always returns -1 if the target is not a planetary body or if there is no target.

* **ORBITBODYATMOSPHERE** -- 1 if the body has an atmosphere, -1 otherwise.
* **ORBITBODYOXYGEN** -- 1 if that atmosphere contains oxygen, -1 otherwise.
* **ORBITBODYSCALEHEIGHT** -- Atmosphere scale height in kilometers.
* **ORBITBODYRADIUS** -- Radius in meters.
* **ORBITBODYMASS** -- Mass in kilograms.
* **ORBITBODYROTATIONPERIOD** -- Rotational period in seconds.
* **ORBITBODYSOI** -- Radius of the sphere of influence in meters.
* **ORBITBODYGEEASL** -- Gravitational acceleration at sea level in *g*.
* **ORBITBODYGM** -- Grav parameter: Gravitational constant G multiplied by mass in kilograms.
* **ORBITBODYATMOSPHERETOP** -- Altitude of the top edge of atmosphere. Actual atmosphere often peters out slightly below that.
* **ORBITBODYESCAPEVEL** -- Escape velocity.
* **ORBITBODYAREA** -- Surface area.
* **TARGETBODYATMOSPHERE**, **TARGETBODYOXYGEN**, **TARGETBODYSCALEHEIGHT**, **TARGETBODYRADIUS**, **TARGETBODYMASS**, **TARGETBODYROTATIONPERIOD**, **TARGETBODYSOI**, **TARGETBODYGEEASL**, **TARGETBODYGM**, **TARGETBODYATMOSPHERETOP**, **TARGETBODYESCAPEVEL**, **TARGETBODYAREA** -- Equivalents of the above for the targeted celestial body, always return -1 if the target is not a celestial body of if there's no target

## Miscellanneous

* **STAGE** -- Number of current stage.
* **SCIENCEDATA** -- Amount of science data in Mits stored in the entire vessel.
* **GEAR**, **BRAKES**, **SAS**, **LIGHTS**, **RCS** -- Status of the said systems returned as 1 if they are turned on and 0 if they are turned off. To format it in a smooth fashion, use a variation on `{0:on;;OFF}` format string.
* **TIMETOIMPACT** -- A very, very rough estimate of the time of contact with the ground, provided no further thrust is applied. Does not take atmosphere or slamming into the side of a mountain into consideration, nor does it account for the fact planets are round. Should still be useful.
* **TIMETOIMPACTSECS** -- Same, but in raw seconds, returns -1 if you aren't falling down yet.
* **SITUATION** -- Current vessel situation, i.e "flying", "orbiting", etc. A predefined string.
* **RANDOM** -- A random number between 0 and 1. Useless on itself but may be interesting when used as an input to JSIVariableAnimator.
* **PODTEMPERATURE** -- The temperature of the exterior of the pod in some arbitrary units. Units become less arbitrary when using Deadly Reentry.
* **SLOPEANGLE** -- The angle between the normal vector of the surface and vertical, i.e. how high would your pitch be if your vertically-oriented ship landed there. Always positive when it's known. Returns -1 if it isn't, so you can hide the output.
* **BIOMENAME** -- The name of the biome the ship is currently in as per science experiment description -- exactly the way MechJeb returns it, because that is where the method originally comes from.
* **BIOMEID** -- The same, but reduced to the name of the biome itself, without distinguishing between altitudes and other conditions.

Whew, that's about all of them.
