# File Overview

I will base the following examples on level 1a DFG magnetometer data from the MMS mission. Given the file `mms2_dfg_f128_l1a_20150317_v0.7.0.cdf`, we want to query the file using IDL's `Help` and `Print` procedures to see which variables, variable attributes, and global attributes it contains.

* [File Info](#File-Access)
  * Open a File
  * File Properties
  * File Contents
* Variable Info
  * Variable Properties
  * Variable Contents
* Attribute Info
  * Attribute Properties
  * Attribute Contents


## File Access

We start by opening the file with `MrCDF_File` and getting information about it using IDL's `Help` procedure.


### Opening a File
To open a CDF file, pass the file name into `MrCDF_File`. It open the file and parse its metadata.

```
;Specify the file name and create a CDF file object
IDL> fname = 'mms2_dfg_f128_l1a_20150317_v0.7.0.cdf'
IDL> odfg  = MrCDF_File(fname)
```


### File Properties

To check the file's compression, encoding, majority, and the number of attributes and variables a file contains, we can use IDL's `Help` procedure:

```
;Query the file by using Help
IDL> help, odfg

MRCDF_FILE  <330>
FILENAME: /Users/argall/Documents/Work/Data/MMS/DFG/mms2_dfg_f128_l1a_20150317_v0.7.0.cdf
  # Global Attributes:        25
  # Variable Attributes:      18
  # R-Variables:              0
  # Z-Variables:              24
  Majority:                   COL_MAJOR
  Encoding/Decoding:          NETWORK_ENCODING/HOST_DECODING
  Compression:                None
```

### File Contents
Next, we can print out all of the metadata associated with the file using the `Print` procedure

```
IDL> print, odfg

FILENAME:                        /Users/argall/Documents/Work/Data/MMS/DFG/mms2_dfg_f128_l1a_20150317_v0.7.0.cdf
   # Global Attributes:       25
   # Variable Attributes:     18
   # R-Variables:             0
   # Z-Variables:             24
GLOBAL ATTRIBUTES:
    0  Data_type               GLOBAL_SCOPE  f128_l1a
    1  Data_version            GLOBAL_SCOPE  v0.7.0
    2  Descriptor              GLOBAL_SCOPE  DFG>Digital Fluxgate Magnetometer
    3  Discipline              GLOBAL_SCOPE  Space Physics>Magnetospheric Science
    4  Generation_date         GLOBAL_SCOPE  20150403
    5  Instrument_type         GLOBAL_SCOPE  Magnetic Fields (space)
    6  Logical_source          GLOBAL_SCOPE  mms2_dfg_fast_l1a
    7  Logical_file_id         GLOBAL_SCOPE  mms2_dfg_f128_l1a_20150317_v0.7.0
    8  Logical_source_descr    GLOBAL_SCOPE  Level 1A DFG Data
    9  Mission_group           GLOBAL_SCOPE  MMS
   10  PI_name                 GLOBAL_SCOPE  J. Burch, W. Magnus,
   11  PI_affiliation          GLOBAL_SCOPE  SwRI, IWF
   12  Project                 GLOBAL_SCOPE  STP>Solar-Terrestrial Physics
   13  Source_name             GLOBAL_SCOPE  MMS2>MMS Satellite Number 2
   14  TEXT                    GLOBAL_SCOPE  L1A DC Magnetic Field
   15  HTTP_LINK               GLOBAL_SCOPE  http://mms.gsfc.nasa.gov/
   16  LINK_TEXT               GLOBAL_SCOPE  Magnetospheric Multiscale (MMS) Mission - NASA
   17  LINK_TITLE              GLOBAL_SCOPE  Magnetospheric Multiscale (MMS) Mission - NASA
   18  MODS                    GLOBAL_SCOPE  -1
   19  File_naming_conventi    GLOBAL_SCOPE  source_datatype_descriptor_yyyyMMdd
   20  Time_resolution         GLOBAL_SCOPE  Configurable
   21  ADID_ref                GLOBAL_SCOPE  -1
   22  Acknowledgement         GLOBAL_SCOPE  -1
   23  Generated_by            GLOBAL_SCOPE  -1
   24  Rules_of_use            GLOBAL_SCOPE  -1
Z-VARIABLES:
    0  Epoch  zVar  CDF_TIME_TT200  [1, 11059072]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  Time
       27  DICT_KEY              VARIABLE_SCOPE  time>TT2000
       28  FIELDNAM              VARIABLE_SCOPE  Time tags
       29  FILLVAL               VARIABLE_SCOPE  -9223372036854775808
       31  LABLAXIS              VARIABLE_SCOPE  Epoch
       33  MONOTON               VARIABLE_SCOPE  INCREASE
       36  VALIDMIN              VARIABLE_SCOPE  -946727959814622001
       37  VALIDMAX              VARIABLE_SCOPE  946728067183999999
       38  VAR_TYPE              VARIABLE_SCOPE  support_data
       39  SCALETYP              VARIABLE_SCOPE  linear
       48  TIME_BASE             VARIABLE_SCOPE  J2000
       49  TIME_SCALE            VARIABLE_SCOPE  Terrestrial Time
    1  mms2_dfg_label  zVar        CDF_CHAR  [3, 1]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  mms2_dfg_label
       28  FIELDNAM              VARIABLE_SCOPE  mms2_dfg_label
       30  FORMAT                VARIABLE_SCOPE  A23
       38  VAR_TYPE              VARIABLE_SCOPE  metadata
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
    3  epoch_stat  zVar  CDF_TIME_TT200  [1, 86399]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  Default time
       28  FIELDNAM              VARIABLE_SCOPE  epoch_stat
       29  FILLVAL               VARIABLE_SCOPE  -9223372036854775808
       31  LABLAXIS              VARIABLE_SCOPE  epoch_stat
       33  MONOTON               VARIABLE_SCOPE  INCREASE
       36  VALIDMIN              VARIABLE_SCOPE  315576066184000000
       37  VALIDMAX              VARIABLE_SCOPE  946728067183999999
       38  VAR_TYPE              VARIABLE_SCOPE  support_data
       39  SCALETYP              VARIABLE_SCOPE  linear
    4  epoch_timetag  zVar  CDF_TIME_TT200  [1, 86399]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  packet timetag
       26  DEPEND_0              VARIABLE_SCOPE  epoch_stat
       28  FIELDNAM              VARIABLE_SCOPE  epoch_timetag
       29  FILLVAL               VARIABLE_SCOPE  -9223372036854775808
       31  LABLAXIS              VARIABLE_SCOPE  epoch_timetag
       33  MONOTON               VARIABLE_SCOPE  INCREASE
       36  VALIDMIN              VARIABLE_SCOPE  315576066184000000
       37  VALIDMAX              VARIABLE_SCOPE  946728067183999999
       38  VAR_TYPE              VARIABLE_SCOPE  support_data
       39  SCALETYP              VARIABLE_SCOPE  linear
    5  delta_t  zVar       CDF_REAL8  [1, 86399]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  delta_t
       26  DEPEND_0              VARIABLE_SCOPE  epoch_timetag
       28  FIELDNAM              VARIABLE_SCOPE  delta_t
       29  FILLVAL               VARIABLE_SCOPE  1.0000000e+31
       30  FORMAT                VARIABLE_SCOPE  E12.2
       34  UNITS                 VARIABLE_SCOPE  s
       36  VALIDMIN              VARIABLE_SCOPE  0.0000000
       37  VALIDMAX              VARIABLE_SCOPE  86400.000
       38  VAR_TYPE              VARIABLE_SCOPE  support_data
       39  SCALETYP              VARIABLE_SCOPE  linear
    6  coarse_timetag  zVar       CDF_UINT4  [1, 86399]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  Packet coarse time tag
       26  DEPEND_0              VARIABLE_SCOPE  epoch_timetag
       28  FIELDNAM              VARIABLE_SCOPE  coarse timetag
       29  FILLVAL               VARIABLE_SCOPE  4294967295
       30  FORMAT                VARIABLE_SCOPE  I12
       31  LABLAXIS              VARIABLE_SCOPE  coarse timetag
       33  MONOTON               VARIABLE_SCOPE  INCREASE
       34  UNITS                 VARIABLE_SCOPE  s
       36  VALIDMIN              VARIABLE_SCOPE  0
       37  VALIDMAX              VARIABLE_SCOPE  4294967294
       38  VAR_TYPE              VARIABLE_SCOPE  support_data
       39  SCALETYP              VARIABLE_SCOPE  linear
    7  fine_timetag  zVar       CDF_UINT4  [1, 86399]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  Packet fine time tag
       26  DEPEND_0              VARIABLE_SCOPE  epoch_timetag
       28  FIELDNAM              VARIABLE_SCOPE  fine timetag
       29  FILLVAL               VARIABLE_SCOPE  4294967295
       30  FORMAT                VARIABLE_SCOPE  I12
       31  LABLAXIS              VARIABLE_SCOPE  fine timetag
       33  MONOTON               VARIABLE_SCOPE  INCREASE
       34  UNITS                 VARIABLE_SCOPE  micro s
       36  VALIDMIN              VARIABLE_SCOPE  0
       37  VALIDMAX              VARIABLE_SCOPE  16777215
       38  VAR_TYPE              VARIABLE_SCOPE  support_data
       39  SCALETYP              VARIABLE_SCOPE  linear
    8  mms2_dfg_serecout  zVar       CDF_UINT1  [1, 86399]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  dfg_serecout
       26  DEPEND_0              VARIABLE_SCOPE  epoch_stat
       28  FIELDNAM              VARIABLE_SCOPE  dfg_serecout
       29  FILLVAL               VARIABLE_SCOPE  ?
       30  FORMAT                VARIABLE_SCOPE  I3
       36  VALIDMIN              VARIABLE_SCOPE  
       37  VALIDMAX              VARIABLE_SCOPE  
       38  VAR_TYPE              VARIABLE_SCOPE  support_data
       39  SCALETYP              VARIABLE_SCOPE  linear
    9  mms2_dfg_packetcounter  zVar       CDF_UINT1  [1, 86399]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  dfg_packetcounter
       26  DEPEND_0              VARIABLE_SCOPE  epoch_stat
       28  FIELDNAM              VARIABLE_SCOPE  dfg_packetcounter
       29  FILLVAL               VARIABLE_SCOPE  ?
       30  FORMAT                VARIABLE_SCOPE  I3
       36  VALIDMIN              VARIABLE_SCOPE  
       37  VALIDMAX              VARIABLE_SCOPE  
       38  VAR_TYPE              VARIABLE_SCOPE  support_data
       39  SCALETYP              VARIABLE_SCOPE  linear
   10  mms2_dfg_syncerror  zVar       CDF_UINT1  [1, 86399]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  dfg_sync_error
       26  DEPEND_0              VARIABLE_SCOPE  epoch_stat
       28  FIELDNAM              VARIABLE_SCOPE  dfg_sync_error
       29  FILLVAL               VARIABLE_SCOPE  ?
       30  FORMAT                VARIABLE_SCOPE  I3
       36  VALIDMIN              VARIABLE_SCOPE  
       37  VALIDMAX              VARIABLE_SCOPE  
       38  VAR_TYPE              VARIABLE_SCOPE  support_data
       39  SCALETYP              VARIABLE_SCOPE  linear
   11  mms2_dfg_hmux  zVar       CDF_UINT1  [1, 86399]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  dfg_hmux
       26  DEPEND_0              VARIABLE_SCOPE  epoch_stat
       28  FIELDNAM              VARIABLE_SCOPE  dfg_hmux
       29  FILLVAL               VARIABLE_SCOPE  ?
       30  FORMAT                VARIABLE_SCOPE  I3
       36  VALIDMIN              VARIABLE_SCOPE  
       37  VALIDMAX              VARIABLE_SCOPE  
       38  VAR_TYPE              VARIABLE_SCOPE  support_data
       39  SCALETYP              VARIABLE_SCOPE  linear
   12  mms2_dfg_commandcounter  zVar       CDF_UINT1  [1, 86399]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  dfg_commandcounter
       26  DEPEND_0              VARIABLE_SCOPE  epoch_stat
       28  FIELDNAM              VARIABLE_SCOPE  dfg_commandcounter
       29  FILLVAL               VARIABLE_SCOPE  ?
       30  FORMAT                VARIABLE_SCOPE  I3
       36  VALIDMIN              VARIABLE_SCOPE  
       37  VALIDMAX              VARIABLE_SCOPE  
       38  VAR_TYPE              VARIABLE_SCOPE  support_data
       39  SCALETYP              VARIABLE_SCOPE  linear
   13  mms2_dfg_sfmode  zVar       CDF_UINT1  [1, 86399]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  dfg_sfmode
       26  DEPEND_0              VARIABLE_SCOPE  epoch_stat
       28  FIELDNAM              VARIABLE_SCOPE  dfg_sfmode
       29  FILLVAL               VARIABLE_SCOPE  ?
       30  FORMAT                VARIABLE_SCOPE  I3
       36  VALIDMIN              VARIABLE_SCOPE  
       37  VALIDMAX              VARIABLE_SCOPE  
       38  VAR_TYPE              VARIABLE_SCOPE  support_data
       39  SCALETYP              VARIABLE_SCOPE  linear
   14  mms2_dfg_range  zVar       CDF_UINT1  [1, 86399]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  dfg_range
       26  DEPEND_0              VARIABLE_SCOPE  epoch_stat
       28  FIELDNAM              VARIABLE_SCOPE  dfg_range
       29  FILLVAL               VARIABLE_SCOPE  ?
       30  FORMAT                VARIABLE_SCOPE  I3
       36  VALIDMIN              VARIABLE_SCOPE  
       37  VALIDMAX              VARIABLE_SCOPE  
       38  VAR_TYPE              VARIABLE_SCOPE  support_data
       39  SCALETYP              VARIABLE_SCOPE  linear
   15  mms2_dfg_pfmode  zVar       CDF_UINT1  [1, 86399]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  dfg_pfmode
       26  DEPEND_0              VARIABLE_SCOPE  epoch_stat
       28  FIELDNAM              VARIABLE_SCOPE  dfg_pfmode
       29  FILLVAL               VARIABLE_SCOPE  ?
       30  FORMAT                VARIABLE_SCOPE  I3
       36  VALIDMIN              VARIABLE_SCOPE  
       37  VALIDMAX              VARIABLE_SCOPE  
       38  VAR_TYPE              VARIABLE_SCOPE  support_data
       39  SCALETYP              VARIABLE_SCOPE  linear
   16  mms2_dfg_synced  zVar       CDF_UINT1  [1, 86399]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  dfg_synced
       26  DEPEND_0              VARIABLE_SCOPE  epoch_stat
       28  FIELDNAM              VARIABLE_SCOPE  dfg_synced
       29  FILLVAL               VARIABLE_SCOPE  ?
       30  FORMAT                VARIABLE_SCOPE  I3
       36  VALIDMIN              VARIABLE_SCOPE  
       37  VALIDMAX              VARIABLE_SCOPE  
       38  VAR_TYPE              VARIABLE_SCOPE  support_data
       39  SCALETYP              VARIABLE_SCOPE  linear
   17  mms2_dfg_extref  zVar       CDF_UINT1  [1, 86399]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  dfg_extref
       26  DEPEND_0              VARIABLE_SCOPE  epoch_stat
       28  FIELDNAM              VARIABLE_SCOPE  dfg_extref
       29  FILLVAL               VARIABLE_SCOPE  ?
       30  FORMAT                VARIABLE_SCOPE  I3
       36  VALIDMIN              VARIABLE_SCOPE  
       37  VALIDMAX              VARIABLE_SCOPE  
       38  VAR_TYPE              VARIABLE_SCOPE  support_data
       39  SCALETYP              VARIABLE_SCOPE  linear
   18  mms2_dfg_excen  zVar       CDF_UINT1  [1, 86399]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  dfg_excen
       26  DEPEND_0              VARIABLE_SCOPE  epoch_stat
       28  FIELDNAM              VARIABLE_SCOPE  dfg_excen
       29  FILLVAL               VARIABLE_SCOPE  ?
       30  FORMAT                VARIABLE_SCOPE  I3
       36  VALIDMIN              VARIABLE_SCOPE  
       37  VALIDMAX              VARIABLE_SCOPE  
       38  VAR_TYPE              VARIABLE_SCOPE  support_data
       39  SCALETYP              VARIABLE_SCOPE  linear
   19  mms2_dfg_apid  zVar       CDF_UINT2  [1, 86399]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  dfg_apid
       26  DEPEND_0              VARIABLE_SCOPE  epoch_stat
       28  FIELDNAM              VARIABLE_SCOPE  dfg_apid
       29  FILLVAL               VARIABLE_SCOPE  65535
       30  FORMAT                VARIABLE_SCOPE  I6
       36  VALIDMIN              VARIABLE_SCOPE  0
       37  VALIDMAX              VARIABLE_SCOPE  644
       38  VAR_TYPE              VARIABLE_SCOPE  support_data
       39  SCALETYP              VARIABLE_SCOPE  linear
   20  mms2_dfg_delay  zVar       CDF_REAL4  [1, 86399]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  dfg_delay
       26  DEPEND_0              VARIABLE_SCOPE  epoch_stat
       28  FIELDNAM              VARIABLE_SCOPE  dfg_delay
       29  FILLVAL               VARIABLE_SCOPE  -1.00000e+31
       30  FORMAT                VARIABLE_SCOPE  E13.6
       36  VALIDMIN              VARIABLE_SCOPE  0.00000
       37  VALIDMAX              VARIABLE_SCOPE  2.00000
       38  VAR_TYPE              VARIABLE_SCOPE  support_data
       39  SCALETYP              VARIABLE_SCOPE  linear
   21  mms2_dfg_samplerate  zVar       CDF_REAL4  [1, 86399]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  dfg_samplerate
       26  DEPEND_0              VARIABLE_SCOPE  epoch_stat
       28  FIELDNAM              VARIABLE_SCOPE  dfg_samplerate
       29  FILLVAL               VARIABLE_SCOPE  -1.00000e+31
       30  FORMAT                VARIABLE_SCOPE  E13.6
       36  VALIDMIN              VARIABLE_SCOPE  0.00781250
       37  VALIDMAX              VARIABLE_SCOPE  0.125000
       38  VAR_TYPE              VARIABLE_SCOPE  support_data
       39  SCALETYP              VARIABLE_SCOPE  linear
   22  epoch_crsf  zVar  CDF_TIME_TT200  [1, 144]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  CRSF time
       28  FIELDNAM              VARIABLE_SCOPE  epoch crsf
       29  FILLVAL               VARIABLE_SCOPE  -9223372036854775808
       33  MONOTON               VARIABLE_SCOPE  INCREASE
       36  VALIDMIN              VARIABLE_SCOPE  315576066184000000
       37  VALIDMAX              VARIABLE_SCOPE  946728067183999999
       38  VAR_TYPE              VARIABLE_SCOPE  support_data
       39  SCALETYP              VARIABLE_SCOPE  linear
   23  crsf_10min  zVar       CDF_REAL8  [1, 144]
  ATTRIBUTES:
       25  CATDESC               VARIABLE_SCOPE  crsf_10min
       26  DEPEND_0              VARIABLE_SCOPE  epoch_crsf
       28  FIELDNAM              VARIABLE_SCOPE  crsf_10min
       29  FILLVAL               VARIABLE_SCOPE  1.0000000e+31
       30  FORMAT                VARIABLE_SCOPE  E12.2
       36  VALIDMIN              VARIABLE_SCOPE  0.50000000
       37  VALIDMAX              VARIABLE_SCOPE  1.5000000
       38  VAR_TYPE              VARIABLE_SCOPE  data
       39  SCALETYP              VARIABLE_SCOPE  linear
```