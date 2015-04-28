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

The `Read` method also accepts the same `COUNT`, `INTERVAL`, `OFFSET`, `REC_START`, and `REC_INTERVAL` keywords as IDL's `cdf_varput` procedure. As a short-cut, we can specify subset of data to read in a similar manner you would create a subarray from an array -- by using the array bounds `[start:stop:stride]`. Let's read the x- and z-components, and only every 1000th record.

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