# Variable Attribute Information

Information about variable attributes within the CDF file can be viewed using the attribute name. This page will demonstrate how to get the variable attribute names and view their values using the `Help` and `Print` procedures.

# Variable Attribute Names

There are a couple of ways to get variable attribute names. The first is to get all variable attribute contained within the file. This is done with the `getAttrNames` function. By default, it will return global attribute names, but if we set the `/VARIABLE_SCOPE` keyword along with `/SHOW`, it will print variable attribute names to the command window.

```
;Start by opening the file.
IDL> fname = 'mms2_dfg_f128_l1a_20150317_v0.7.0.cdf'
IDL> oDFG  = MrCDF_File(fname)

;Show variable attribute names
IDL> vAttrNames = oDFG -> GetAttrNames(/SHOW, /VARIABLE_SCOPE)

CATDESC
DICT_KEY
FIELDNAM
FILLVAL
LABLAXIS
MONOTON
VALIDMIN
VALIDMAX
VAR_TYPE
SCALETYP
TIME_BASE
TIME_SCALE
FORMAT
DEPEND_0
LABL_PTR_1
UNITS
VAR_NOTES
DISPLAY_TYPE
```

The second way uses the `getVarAttrNames` function method to retrieve the variable attribute names of a particular variable. To show the subset of attribute names for variable 'mms2_dfg_123', 

```
IDL> vAttrNames = oDFG -> GetVarAttrNames('mms2_dfg_123', /SHOW)

CATDESC
DEPEND_0
FIELDNAM
FILLVAL
FORMAT
LABL_PTR_1
UNITS
VALIDMIN
VALIDMAX
VAR_TYPE
VAR_NOTES
DISPLAY_TYPE
```

# Variable Attribute Properties

The `Help` procedure will display basic information about variable attributes, include attribute number, name, and scope. The `Print` procedure will provide more details. Variable attributes can be accessed through the `oDFG` CDF object in two ways: `oDFG['varattr_name']` or `oDFG['variable_name', 'varattr_name']`. I will use the second method for this example.

```
IDL> help, oDFG['mms2_dfg_123', 'DEPEND_0']
 26  DEPEND_0              VARIABLE_SCOPE

IDL> print, oDFG['mms2_dfg_123', 'DEPEND_0']
Name:                  DEPEND_0
   Number:             26
   Scope:              VARIABLE_SCOPE
   Max G-Entry:        -1
   Num G-Entries:      0
   Max R-Entry:        -1
   Num R-Entries:      0
   Max Z-Entry:        23
   Num Z-Entries:      20
   CDF Type:           ['CDF_CHAR', 'CDF_CHAR', 'CDF_CHAR', 'CDF_CHAR', 'CDF_CHAR', 'CDF_CHAR', 'CDF_CHAR', 'CDF_CHAR', 'CDF_CHAR', 'CDF_CHAR', 'CDF_CHAR', 'CDF_CHAR', 'CDF_CHAR', 'CDF_CHAR', 'CDF_CHAR', 'CDF_CHAR', 'CDF_CHAR', 'CDF_CHAR', 'CDF_CHAR', 'CDF_CHAR']
   Entry Mask:         [0, 0, 1, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 1]
```