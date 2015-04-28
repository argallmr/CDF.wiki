# Close a CDF File

When finished, the CDF file must be closed. The best way to do this is to destroy the CDF file object

```
;Close the CDF file and destroy the CDF object
obj_destroy, oCDF
```

But there is also a `Close` method. The `Close` method will close the CDF, but keep the CDF object valid so that you can change file names and explore a different file.

```
;Close the CDF file
oCDF -> Close
```