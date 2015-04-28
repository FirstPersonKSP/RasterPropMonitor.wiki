### RasterPropMonitor v0.19

Significant Changes:
* The formatting string KDT (previously used for displaying UT and MET) now adds one to the day field (lower-case 'ddd').  This change will allow UTSECS displayed with `yyy:ddd` to match the UT displayed by the KSP UI.  A new formatting string MET can be used for situations where that feature is undesirable (such as for METSECS).  The whole days field `DDD` is unchanged, so displays using `KDT+DDDD:hh:mm:ss` for METSECS are unaffected by this change.  **Existing configs** using METSECS and time to apses will need to be updated.

New Features:
* New variables SASMODESTABILITY, SASMODEPROGRADE, SASMODENORMAL, SASMODERADIAL, SASMODETARGET, SASMODEMANEUVER to report the new 0.90 SAS modes.
* New variables TARGETDISTANCESCALEDX and TARGETDISTANCESCALEDY that provide a value between -100 and +100 for each axis courtesy artwhaley.
* New crew member suffixes TITLE, LEVEL, and EXPERIENCE (eg. CREW_0_TITLE).
* A page for NavyFish's Docking Port Alignment Indicator in the included RPM MFD.
* Add JSIInternalRPMButtons for all of the SAS modes added in 0.90, so IVA builders can add SAS control switches.
* Add [[Custom Variables]] (prefixed by CUSTOM_) that allow IVA developers to create their own custom compound alerts.
* Variables for asteroids: TARGETSIGNALSTRENGTH, TARGETSIGNALSTRENGTHCAPTION, TARGETLASTOBSERVEDTIMEUT, TARGETLASTOBSERVEDTIMESECS, and TARGETSIZECLASS.
* Add support to control arming / disarming asteroid grapples in the Target Menu.
* Added nli2work's SPP configs to the RPM distro.

Bug Fixes:
* TGTRELX, TGTRELY, TGTRELZ fixed courtesy artwhaley.
* KSP 1.0 compatibility fixes.

Miscellany:
* Bundled Module Manager updated to version 2.6.1.
* MechJebRPM compiled against MechJeb 2.5.

For prior changes, see [[Changes in previous versions]].
