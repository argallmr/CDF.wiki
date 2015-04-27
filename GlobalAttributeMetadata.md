# Global Attribute Information

Information about global attributes within the CDF file can be viewed using the attribute name. This page will demonstrate how to get the global attribute names and view their values using the `Help` and `Print` procedures.


## Global Attribute Names

After opening the CDF file in IDL, we can call the `getAttrNames` function method to get all of the global attribute names. If we also set the `/SHOW` keyword, it will print the names to the command window.

```
;Start by opening the file.
IDL> fname = 'mms2_dfg_f128_l1a_20150317_v0.7.0.cdf'
IDL> oDFG  = MrCDF_File(fname)

;Display the attribute names.
IDL> attrnames = oDFG -> getAttrNames(/SHOW)

Data_type
Data_version
Descriptor
Discipline
Generation_date
Instrument_type
Logical_source
Logical_file_id
Logical_source_description
Mission_group
PI_name
PI_affiliation
Project
Source_name
TEXT
HTTP_LINK
LINK_TEXT
LINK_TITLE
MODS
File_naming_convention
Time_resolution
ADID_ref
Acknowledgement
Generated_by
Rules_of_use
```

## Global Attribute Properties

The `Help` procedure will display basic information about global attributes, include attribute number, scope, and value. The `Print` procedure will provide more details.

```
IDL> help, oDFG['Descriptor']
  2  Descriptor              GLOBAL_SCOPE  DFG>Digital Fluxgate Magnetometer

IDL> print, oDFG['Descriptor']
Name:                  Descriptor
   Number:             2
   Scope:              GLOBAL_SCOPE
   Max G-Entry:        0
   Num G-Entries:      1
   Max R-Entry:        -1
   Num R-Entries:      0
   Max Z-Entry:        -1
   Num Z-Entries:      0
   CDF Type:           ['CDF_CHAR']
   Entry Mask:         [1]
```