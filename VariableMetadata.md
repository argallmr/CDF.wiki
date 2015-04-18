# Variable Information

Obtaining, reading, and writing information about CDF variables depends on knowing their variables names. This page will describe how to view variable names, their datatypes and sizes, as well as their variable attribute information.

## Display Variable Names

To get the names of all variables within the CDF file, use the `getVarNames` method. By itself, it returns a string array of all variable names. Using the `/SHOW` keyword will also print the names to the command window.

```
;Start by opening the file.
IDL> fname = 'mms2_dfg_f128_l1a_20150317_v0.7.0.cdf'
IDL> oDFG  = MrCDF_File(fname)

;Display the variable names.
IDL> varnames = oDFG -> getVarNames(/SHOW)

Epoch
mms2_dfg_label
mms2_dfg_123
epoch_stat
epoch_timetag
delta_t
coarse_timetag
fine_timetag
mms2_dfg_serecout
mms2_dfg_packetcounter
mms2_dfg_syncerror
mms2_dfg_hmux
mms2_dfg_commandcounter
mms2_dfg_sfmode
mms2_dfg_range
mms2_dfg_pfmode
mms2_dfg_synced
mms2_dfg_extref
mms2_dfg_excen
mms2_dfg_apid
mms2_dfg_delay
mms2_dfg_samplerate
epoch_crsf
crsf_10min
```

## Variable Properties
Using the `Help` procedure with a variable will show the variable name and number, its CDF datatype, and its dimension sizes. For this example, we will use the variable `mms2_dfg_123`., but the information is available for any variables simply by changing the variable name. 

```
IDL> help, oDFG['mms2_dfg_123']
MRCDF_VARIABLE   <443>
  2  mms2_dfg_123  zVar       CDF_REAL4  [3, 11059072]
``` 

## Variable Attributes
`Print` additionally provides compression type and level (for gZip compression), and all attribute names, numbers, and values associated with the variable. Again we use `mms2_dfg_123` for the example, but this applies to any variable.

```
IDL> print, oDFG['mms2_dfg_123']
  2  mms2_dfg_123  zVar       CDF_REAL4  [3, 11059072]
ATTRIBUTES:
     25  CATDESC               VARIABLE_SCOPE  DC B in DFG123
     26  DEPEND_0              VARIABLE_SCOPE  Epoch
     28  FIELDNAM              VARIABLE_SCOPE  DC B
     29  FILLVAL               VARIABLE_SCOPE  -1.00000e+31
     30  FORMAT                VARIABLE_SCOPE  E13.6
     32  LABL_PTR_1            VARIABLE_SCOPE  mms2_dfg_label
     34  UNITS                 VARIABLE_SCOPE  nT
     36  VALIDMIN              VARIABLE_SCOPE  [-110000., -110000., -110000.]
     37  VALIDMAX              VARIABLE_SCOPE  [110000., 110000., 110000.]
     38  VAR_TYPE              VARIABLE_SCOPE  data
     40  VAR_NOTES             VARIABLE_SCOPE  DFG [3]
     42  DISPLAY_TYPE          VARIABLE_SCOPE  time_series
``` 