# Read Variable Data

Once the file is open and we know the name of the variable for which we want data, we can use the `Read` method to read data from the file.

```
;File and variable names
filename = 'mms2_dfg_f128_l1a_20150317_v0.7.0.cdf'
varname  = 'mms2_dfg_123'

;Open the file
oDFG = MrCDF_File(filename)

;Read variable data
data = oDFG -> Read(varname)

;Ask about the data
IDL> help, data
DATA            FLOAT     = Array[3, 11059072]
```

## Returning Dependent Variable Data

Often, data will depend on an independent variable. To return all dependent variable data, we can use the `DEPEND_0`, `DEPEND_1`, `DEPEND_2`, and `DEPEND_3` keywords. Since `'mms2_dfg_123'` depends on time only, we will ask only for the `DEPEND_0` data.

```
;Read dependent and independent variable data
data = oDFG -> Read(varname, DEPEND_0=depend_0)

;Ask about the data
IDL> help, data, depend_0
DATA            FLOAT     = Array[3, 11059072]
DEPEND_0        LONG64    = Array[1, 11059072]
```


## Specify Time Interval

For variables that have a `DEPEND_0` variable that has a CDF datatype of `CDF_EPOCH`, `CDF_EPOCH16` or `CDF_TIME_TT2000`, we can select a subset of the data by specifying a time interval. If we want data between `13:00` and `14:00 UTC` on `2015-03-17`, we can specify `REC_START` and `REC_END` as ISO-8601 date-time strings.

```
;Specify time interval
sTime = '2015-03-17T13:00:00Z'
eTime = '2015-03-17T14:00:00Z'

;Read the data
data = oDFG -> Read(varname, DEPEND_0=depend_0, REC_START=sTime, REC_END=eTime)

;Inquire about the data
IDL> help, data, depend_0
DATA            FLOAT     = Array[3, 460796]
DEPEND_0        LONG64    = Array[1, 460796]

;Print the first and last times
IDL> print, MrCDF_Epoch_Encode([depend_0[0], depend_0[-1]])
17-Mar-2015 13:00:00.002081586
17-Mar-2015 13:59:59.995735531
```


## Specify Bounds

In IDL, array access is performed by specifying `[start:stop:stride]`

```
array = findgen(10)
print, array[0:9:2]
      0.00000      2.00000      4.00000      6.00000      8.00000
```

We can read data from CDFs in a similar manner by specifying `REC_START`, `REC_COUNT` and `REC_INTERVAL` (for the record-varying dimension) or `OFFSET`, `COUNT` and `INTERVAL` (for depend-dimensions) keywords. As a shortcut, however, we can use the `BOUNDS` keyword, which takes a string of the form `'[start:stop:stride]'`. It will read data form a CDF as if you were accessing a data array directly in IDL. As an example, let's read every 1000th record of the x- and z-components of the magnetic field.

```
;Specify the array bounds
bounds = '[0:2:2, 0:*:1000]'

;Read the data
data = oDFG -> Read(varname, DEPEND_0=depend_0, BOUNDS=bounds)

IDL> help, data, depend_0
DATA            FLOAT     = Array[2, 11060]
DEPEND_0        LONG64    = Array[1, 11060]

;Show the new time spacing
IDL> print, MrCDF_Epoch_Encode(depend_0[0:1])
17-Mar-2015 00:00:00.561147132
17-Mar-2015 00:00:08.373718132
```


## Read a Single File
If you want to read variable data from a single CDF file and do not want to go through the hassle of creating an object, then use the `MrCDF_Read` function. It takes a file and variable name as inputs, and has all of the capabilities of the `Read` method described above. As an example, lets read the same magnetic field and epoch time data, but now with the `MrCDF_Read` function.

```
;File and variable names
filename = 'mms2_dfg_f128_l1a_20150317_v0.7.0.cdf'
varname  = 'mms2_dfg_123'

;Read the data
data = MrCDF_Read(filename, varname, DEPEND_0=depend_0)

;Ask about the data
IDL> help, data, depend_0
DATA            FLOAT     = Array[3, 11059072]
DEPEND_0        LONG64    = Array[1, 11059072]
```


## Read Multiple Files
To read data from single variable across multiple files into a single array, use `MrCDF_nRead`.

```
;File and variable names
filename = ['mms2_dfg_f128_l1a_20150317_v0.7.0.cdf', $
            'mms2_dfg_f128_l1a_20150318_v0.7.0.cdf']
varname  = 'mms2_dfg_123'

;Read the data
data = MrCDF_nRead(filename, varname, DEPEND_0=depend_0)

;Ask about the data
IDL> help, data, depend_0
DATA            FLOAT     = Array[3, 22116992]
DEPEND_0        LONG64    = Array[1, 22116992]
```

A time interval can be specified with the `TSTART` and `TEND` keywords. Data files must be arranged in chronological order for best results.