# Sample File

On this page, we will go through the basics of writing a file. Each section builds on the one before it to create a complete CDF file.

* [Create File](#create-the-file)
* [Global Attributes](#global-attributes)
* [Variables](#variables)
* [Variable Attributes](#variable-attributes)
* [Close File](#close-the-file)

## Create the file

First, we create a new MrCDF_File object and CDF file.

```
;Choose the file name
fname = 'test.cdf'

;Open the file for writing. Clobber any pre-existing file by the same name
oCDF = MrCDF_File(fname, /CREATE, /CLOBBER)
```

## Global Attributes

Now, write several global attributes. The ones chosen for this example are unofficial (i.e. they are not in the ISTP guidelines). You can create global attributes in either one or two steps. Both will be demonstrated.

```
;Generate today's date as YYYY-MM-DD and as a TT2000 epoch value
caldat, systime(1, /JULIAN, /UTC), month, day, year
today  = string(year, month, day, FORMAT='(%"%04i-%02i-%02i")')
cdf_tt2000, t0, year, month, day, /COMPUTE_EPOCH

;Create global attributes
oCDF -> CreateAttr, 'Author'
oCDF -> CreateAttr, 'Date'
oCDF -> CreateAttr, 'Epoch_Date'
oCDF -> CreateAttr, 'Institution'

;Write global attribute data
;   - The CDF_EPOCH keyword is required for CDF Epoch variables.
oCDF -> WriteGlobalAttr, 'Author',      'Rocky Squirrel'
oCDF -> WriteGlobalAttr, 'Date',        today
oCDF -> WriteGlobalAttr, 'Epoch_Date',  t0, /CDF_EPOCH
oCDF -> WriteGlobalAttr, 'Institution', 'Whatsamatta U.'

;Now create a global attribute in one step
oCDF -> WriteGlobalAttr, /CREATE, 'FileNumber',  03152345
oCDF -> WriteGlobalAttr, /CREATE, 'Fav_Letters', ['A', 'R', 'Z']

;Add an entry to the FAV_LETTERS attribute
;   - GENTRYNUM is the 0-based array index
oCDF -> WriteGlobalAttr, 'Fav_Letters', 'I', GENTRYNUM=3
```

## Variables

Variables can also be created in one or two steps. If you choose to do so, you will need to specify the record and dimensional variance, data type, and dimension and record allocation to ensure that all of the data, when written, is stored contiguously within the CDF file. If you choose the all-in-one, this step is taken care of for you.

CDF variables are written in a row-major fashion, while IDL is column-major. This means that you will have to place your time varying dimension last. In the example below, we create a time series dataset `TIME_SERIES` that depends only on the time variable `EPOCH`. The time series will be 100 samples, or records, with no other dimensions. Therefore, its dimensions will be `[1,100]`

Our spectrogram dataset will be 100 records in each of 32 energy bins and 19 pitch angle bins. Thus, the spectrogram will have dimensions of `[32,19,100]`.

```
;Number of records and dimension sizes
nRecs   = 100
nPitch  = 19
nEnergy = 32

;Create variables
time        = t0 + l64indgen(nRecs) * long64(1d9)
pitch_bin   = findgen(nPitch) * 10.0
energy_bin  = findgen(nEnergy)
time_series = randomu(1, 1, nRecs)
spectrogram = randomu(4, nEnergy, nPitch, nRecs)

;Create time and spectrogram data
oCDF -> CreateVar, 'Epoch', 'CDF_EPOCH', 'NOVARY', ALLOCATERECS=nRecs
oCDF -> CreateVar, 'Spectrogram', 'CDF_FLOAT', ['VARY', 'VARY'], $
                   DIMENSIONS=[nEnergy, nPitch], ALLOCATERECS=nRecs

;Write the variable data
oCDF -> WriteVar, 'Epoch',       time
oCDF -> WriteVar, 'Spectrogram', spectrogram

;Now create and write the other variables, each in a single step
oCDF -> WriteVar, /CREATE, 'Pitch_Angle', pitch_bin
oCDF -> WriteVar, /CREATE, 'Energy',      energy_bin
oCDF -> WriteVar, /CREATE, 'Time_Series', time_series, COMPRESSION='GZIP', GZIP_LEVEL=6
```

## Variable Attributes

Variable attributes are shared among the variables, so it makes more sense to create them in one step, then assign values based on the variable they describe in another set. For this section, I will use a subset of the standard ISTP variable attributes.

Note that the time series depends on the epoch variable, so its DEPEND_0 attribute points to it. Also, the row-major nature of CDF files means that dependent variable information must be ordered as `[DEPEND_3, DEPEND_2, DEPEND_1, DEPEND_0]`, hence the order of the spectrogram dimensions and its associated dependencies.

```
;Create the variable attributes
oCDF -> CreateAttr, /VARIABLE_SCOPE, 'CATDESC'
oCDF -> CreateAttr, /VARIABLE_SCOPE, 'DEPEND_0'
oCDF -> CreateAttr, /VARIABLE_SCOPE, 'DEPEND_1'
oCDF -> CreateAttr, /VARIABLE_SCOPE, 'DEPEND_2'
oCDF -> CreateAttr, /VARIABLE_SCOPE, 'UNITS'

;Epoch
oCDF -> WriteVarAttr, 'Epoch', 'CATDESC', 'TT2000 time tags.'
oCDF -> WriteVarAttr, 'Epoch', 'UNITS',   'ns'

;Pitch_Bin
oCDF -> WriteVarAttr, 'Pitch_Angle', 'CATDESC', 'Pitch angle bin.'
oCDF -> WriteVarAttr, 'Pitch_Angle', 'UNITS',   'degrees'

;Energy_Bin
oCDF -> WriteVarAttr, 'Energy', 'CATDESC', 'Energy bin.'
oCDF -> WriteVarAttr, 'Energy', 'UNITS',   'eV'

;Time_Series
oCDF -> WriteVarAttr, 'Time_Series', 'CATDESC',  'Time series data.'
oCDF -> WriteVarAttr, 'Time_Series', 'DEPEND_0', 'Epoch'
oCDF -> WriteVarAttr, 'Time_Series', 'UNITS',    'm'

;Time_Series
oCDF -> WriteVarAttr, 'Spectrogram', 'CATDESC',  'Time series data.'
oCDF -> WriteVarAttr, 'Spectrogram', 'DEPEND_0', 'Epoch'
oCDF -> WriteVarAttr, 'Spectrogram', 'DEPEND_1', 'Pitch_Angle'
oCDF -> WriteVarAttr, 'Spectrogram', 'DEPEND_2', 'Energy'
oCDF -> WriteVarAttr, 'Spectrogram', 'UNITS',    'Flux'
```

## Close the File

To flush the CDF file buffers, delete temporary files, and close the CDF file, destroy your object.

```
;Destroy the object to cleanup
obj_destroy, oCDF
```