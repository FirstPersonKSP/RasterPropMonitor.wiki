Version 0.10 deprecates a number of variables that previously returned pre-formatted strings, due to the availability of new custom formatters. The following is a list of all variables and their suggested replacements -- that is what the deprecated variables are actually doing right now and will keep doing until they are removed:

* LONGITUDE_DMS -> LONGITUDE {0:DMSd+ mm+ ss+ E}
* LATITUDE_DMS -> LATITUDE {0:DMSd+ mm+ ss+ N}
* TARGETLONGITUDE_DMS -> TARGETLONGITUDE {0:DMSd+ mm+ ss+ E}
* TARGETLATITUDE_DMS -> TARGETLATITUDE {0:DMSd+ mm+ ss+ N}
* TIMETOIMPACT -> TIMETOIMPACTSECS {0:KDTddd:hh:mm:ss.f}
* MNODETIME -> MNODETIMESECS {0:KDT+yy:ddd:hh:mm:ss.f}
* MNODEBURNTIME -> MNODEBURNTIMESECS {0:KDThh:mm:ss.f}
* ORBPERIOD -> ORBPERIODSECS {0:KDTyy:ddd:hh:mm:ss.f}
* TIMETOAP -> TIMETOAPSECS {0:KDTyy:ddd:hh:mm:ss.f}
* TIMETOPE -> TIMETOPESECS {0:KDT-yy:ddd:hh:mm:ss.f}
* UT -> UTSECS {0:KDTyy:ddd:hh:mm:ss.f}
* MET -> METSECS {0:KDTyy:ddd:hh:mm:ss.f}
* TIMETOANWITHTARGET -> TIMETOANWITHTARGETSECS {0:KDT-yy:ddd:hh:mm:ss.f}
* TIMETODNWITHTARGET -> TIMETODNWITHTARGETSECS {0:KDT-yy:ddd:hh:mm:ss.f}
* TARGETTIMETOAP -> TARGETTIMETOAPSECS {0:KDTyy:ddd:hh:mm:ss.f}
* TARGETTIMETOPE -> TARGETTIMETOPESECS {0:KDT-yy:ddd:hh:mm:ss.f}
* TARGETORBPERIOD -> TARGETORBPERIODSECS {0:KDTyy:ddd:hh:mm:ss.f}
