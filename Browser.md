# CDF File Browser

The CDF file browser can be used to explore the contents of a CDF file and import data into IDL.

## Browsing Contents

The structure of the CDF file is represented as a tree widget on the left-side of the browser. Expand each folder to view the variables and attributes contained in the file. Then, click on a folder or leaf node to display information about the selection in the text box to the right.

![CDF File Browser](https://raw.githubusercontent.com/wiki/argallmr/CDF/images/file_browser.png)

## Importing Data

In the lower-right corner of the browser, there is a button that says `Import`. Clicking on it will import the data of the currently selected variable or attribute into IDL at the `%Main` IDL level. The editable text box to the right indicates the variable name that will contain the data.

In the image, I have selected the variable `mms2_dfg_123` and left its name as `mms2_dfg_123` in the text box. After clicking the `Import` button, IDL displays the following message:

```
A variable named "mms2_dfg_123" has been created at the main IDL level.
```

We can then make use of the variable data.

```
IDL> help, mms2_dfg_123
MMS2_DFG_123    FLOAT     = Array[3, 11059072]
```