# Open a CDF

The `MrCDF_File` object can be used to read, write, and create CDF files. To select a file to be opened, simply call `MrCDF_File` with no arguments. A file selection GUI will open and ask you to select a CDF file.

```
;Open a file in read-only mode using a GUI
oCDF = MrCDF_File()
```

![Select a CDF File](https://raw.githubusercontent.com/wiki/argallmr/CDF/images/file_select.png)

To by-pass the GUI, supply a file name.

```
;CDF file name
filename = 'mms4_edi_slow_l1a_efield_20150422_v0.1.0.cdf'
oCDF     = MrCDF_File(filename)
```

## Write and Create

To open an existing file for writing, set the `/MODIFY` keyword

```
;Modify an existing CDF
oCDF = MrCDF_File(filename, /MODIFY)
```

Or, to create a file, set the `/CREATE` keyword

```
;Create a CDF file 
oCDF = MrCDF_File(filename, /CREATE)
```

If you want to over-write an existing file, also set the `/CLOBBER` keyword

```
;Create a CDF file 
oCDF = MrCDF_File(filename, /CREATE, /CLOBBER)
```

## More Options

Through other keywords, you can set the file compression, majority, and encoding. You can also turn on file validation and create multi-file CDFs.