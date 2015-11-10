# Import as Structure

The contents of a CDF file can be imported easily into IDL as a data structure. This is true for the entire file, or for a single variable or attribute.

* [Import File](#import-entire-file)
* [Import Variable](#import-variable)
* [Import Attribute](#import-attribute)

## Import Entire File

To import the entire file into IDL, use the `ToStruct` method. You can choose to read the variable data with the `/READ_DATA` keyword. You will see that each attribute and variable is its own nested structure.

```
;Name of the file to be imported
fname = 'mms1_edi_fast_l1a_amb_20151003_v0.6.3.cdf'

;Create the MrCDF_File object
oCDF = MrCDF_File(fname)

;Import file as a structure
data = oCDF -> ToStruct(/READ_DATA)

;Show contents of data structure
IDL> help, data
** Structure <26c76c8>, 52 tags, length=20984, data length=19667, refs=1:
   _NAME           STRING    'mms1_edi_fast_l1a_amb_20151003_v0.6.3.cdf'
   _ENCODING       STRING    'NETWORK_ENCODING'
   _DECODING       STRING    'HOST_DECODING'
   _MAJORITY       STRING    'COL_MAJOR'
   _NGLOBALATTRS   INT             26
   _NVARATTRS      INT             16
   _NRVARS         LONG                 0
   _NZVARS         LONG                18
   TITLE           STRUCT    -> <Anonymous> Array[1]
   FILE_NAMING_CONVENTION
                   STRUCT    -> <Anonymous> Array[1]
   DATA_TYPE       STRUCT    -> <Anonymous> Array[1]
   LOGICAL_SOURCE_DESCRIPTION
                   STRUCT    -> <Anonymous> Array[1]
   MISSION_GROUP   STRUCT    -> <Anonymous> Array[1]
   PI_AFFILIATION  STRUCT    -> <Anonymous> Array[1]
   SOURCE_NAME     STRUCT    -> <Anonymous> Array[1]
   PROJECT         STRUCT    -> <Anonymous> Array[1]
   PI_NAME         STRUCT    -> <Anonymous> Array[1]
   DATA_VERSION    STRUCT    -> <Anonymous> Array[1]
   TEXT            STRUCT    -> <Anonymous> Array[1]
   INSTRUMENT_TYPE STRUCT    -> <Anonymous> Array[1]
   DESCRIPTOR      STRUCT    -> <Anonymous> Array[1]
   DISCIPLINE      STRUCT    -> <Anonymous> Array[1]
   ACKNOWLEDGEMENT STRUCT    -> <Anonymous> Array[1]
   LINK_TITLE      STRUCT    -> <Anonymous> Array[1]
   GENERATED_BY    STRUCT    -> <Anonymous> Array[1]
   RULES_OF_USE    STRUCT    -> <Anonymous> Array[1]
   GENERATION_DATE STRUCT    -> <Anonymous> Array[1]
   HTTP_LINK       STRUCT    -> <Anonymous> Array[1]
   LINK_TEXT       STRUCT    -> <Anonymous> Array[1]
   MODS            STRUCT    -> <Anonymous> Array[1]
   TIME_RESOLUTION STRUCT    -> <Anonymous> Array[1]
   ADID_REF        STRUCT    -> <Anonymous> Array[1]
   LOGICAL_SOURCE  STRUCT    -> <Anonymous> Array[1]
   LOGICAL_FILE_ID STRUCT    -> <Anonymous> Array[1]
   EPOCH           STRUCT    -> <Anonymous> Array[1]
   EPOCH_ANGLE     STRUCT    -> <Anonymous> Array[1]
   EPOCH_TIMETAG   STRUCT    -> <Anonymous> Array[1]
   DELTA_T         STRUCT    -> <Anonymous> Array[1]
   MMS1_EDI_AMB_GDU1_RAW_COUNTS1
                   STRUCT    -> <Anonymous> Array[1]
   MMS1_EDI_AMB_GDU2_RAW_COUNTS1
                   STRUCT    -> <Anonymous> Array[1]
   MMS1_EDI_AMB_PHI
                   STRUCT    -> <Anonymous> Array[1]
   MMS1_EDI_AMB_THETA
                   STRUCT    -> <Anonymous> Array[1]
   MMS1_EDI_PITCH_GDU1
                   STRUCT    -> <Anonymous> Array[1]
   MMS1_EDI_PITCH_GDU2
                   STRUCT    -> <Anonymous> Array[1]
   MMS1_EDI_AMB_DWELL
                   STRUCT    -> <Anonymous> Array[1]
   MMS1_EDI_AMB_ENERGY1
                   STRUCT    -> <Anonymous> Array[1]
   MMS1_EDI_AMB_ENERGY2
                   STRUCT    -> <Anonymous> Array[1]
   MMS1_EDI_AMB_PITCHMODE
                   STRUCT    -> <Anonymous> Array[1]
   MMS1_EDI_AMB_PACMO
                   STRUCT    -> <Anonymous> Array[1]
   MMS1_EDI_AMB_OPTICS
                   STRUCT    -> <Anonymous> Array[1]
   EPOCH_CRSF      STRUCT    -> <Anonymous> Array[1]
   CRSF_10MIN      STRUCT    -> <Anonymous> Array[1]
```

## Import Variable

To import a single variable as a structure, we make use of bracket overloading. If we pick `mms1_edi_amb_gdu1_raw_counts1` to be imported, then

```
;Import variable data as structure
varData = oCDF['mms1_edi_amb_gdu1_raw_counts1'] -> ToStruct(/READ_DATA)

;View contents
IDL> help, varData
** Structure <269cb28>, 21 tags, length=1632528, data length=1632460, refs=1:
   _NAME           STRING    'mms1_edi_amb_gdu1_raw_counts1'
   _DATA           UINT      Array[1, 815744]
   _TYPE           STRING    'VARIABLE'
   _CDF_TYPE       STRING    'CDF_UINT2'
   _NELEMENTS      LONG            815744
   _NDIMENSIONS    INT              0
   _DIMENSIONS     LONG                 0
   _ISZVAR         BYTE         1
   _RECVAR         STRING    'VARY'
   _DIMVAR         BYTE         0
   CATDESC         STRUCT    -> <Anonymous> Array[1]
   DEPEND_0        STRUCT    -> <Anonymous> Array[1]
   FIELDNAM        STRUCT    -> <Anonymous> Array[1]
   FORMAT          STRUCT    -> <Anonymous> Array[1]
   LABLAXIS        STRUCT    -> <Anonymous> Array[1]
   UNITS           STRUCT    -> <Anonymous> Array[1]
   VALIDMIN        STRUCT    -> <Anonymous> Array[1]
   VALIDMAX        STRUCT    -> <Anonymous> Array[1]
   VAR_TYPE        STRUCT    -> <Anonymous> Array[1]
   SCALETYP        STRUCT    -> <Anonymous> Array[1]
   DISPLAY_TYPE    STRUCT    -> <Anonymous> Array[1]
```

## Import Attribute

Use a similar technique to import attribute data. Say we want to import the global attribute `Generated_by`.

```
;Import the global attribute data
attData = oCDF['Generated_by'] -> ToStruct()

;View data
IDL> help, attData
** Structure <2696d98>, 6 tags, length=88, data length=84, refs=1:
   _NAME           STRING    'Generated_by'
   _TYPE           STRING    'ATTRIBUTE'
   _SCOPE          STRING    'GLOBAL_SCOPE'
   _DATA           STRING    'UNH Instrument Team Facility'
   _CDF_TYPE       STRING    'CDF_CHAR'
   _NELEMENTS      LONG                 1
```
