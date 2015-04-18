# Overview

I will base the following examples on level 1a DFG magnetometer data from the MMS mission. Given the file `mms2_dfg_f128_l1a_20150317_v0.7.0.cdf`, we want to query the file using IDL's `Help` and `Print` procedures to see which variables, variable attributes, and global attributes it contains.

The sections that follow demonstrate how to view file contents. Check other examples in the sidebar to read, write, and copy data in files.

* [File Info](#file-info)
  * [Open a File](#opening-a-file)
  * [File Properties](#file-properties)
  * [File Contents](#file-contents)
* [Variable Info](#variable-info)
  * [Variable Properties](#variable-properties)
  * [Variable Contents](#variable-contents)
* [Attribute Info](#attribute-info)
  * [Attribute Properties](#attribute-properties)
  * [Attribute Contents](#attribute-contents)


## File Info

We start by opening the file with `MrCDF_File` and getting information about it using IDL's `Help` procedure.


## Opening a File
To open a CDF file, pass the file name into `MrCDF_File`. It open the file and parse its metadata, then returns a CDF file object that can be used to access all of the file information.

```
;Specify the file name and create a CDF file object
IDL> fname = 'mms2_dfg_f128_l1a_20150317_v0.7.0.cdf'
IDL> odfg  = MrCDF_File(fname)
```