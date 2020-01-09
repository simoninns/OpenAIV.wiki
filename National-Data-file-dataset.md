# Chart data set records
## Overview
Chart data set records are collections of related data that can be represented using charts.  Note that this does not include mappable data sets (data that can be represented geographically); as that has it's own type.

## Data structure
The data set records are variable length records based on the number of variables and the amount of data.

The dataset header is 28 bytes long and is followed by the 56 byte data chart header (total 84 bytes):

* 000: 28 bytes - dataset header
* 028: 25 bytes - number of dimensions/variables
* 054: 4 bytes - offset to data area
* 058: 1 byte - datum size
* 059: 1 byte - additive flag
* 060: 4 bytes - normalizing factor
* 064: 1 byte - normalizing type flag
* 065: 1 byte - scaling factor type flag
* 066: 4 bytes - unused
* 070: 10 bytes - supported chart type flags (10 flags)
* 080: 1 byte - default display method
* 081: 3 bytes - colour set
* 084: variable length - data points

Each field represents the following information:

* dataset header - bytes 2 to 5 contain the 32 bit item address of the dataset's footnotes (pointer to an essay record)
* number of dimensions/variables - Number of variables in the dataset (represented by each non-zero byte) - dimensions in the variables (represented by the value of the non-zero bytes)
* offset to data area - The byte offset to the data area
* datum size - Number of bytes per datum in the data area (1,2 or 4)
* Flag indicating if the data is additive (>0) / non-additive (=0)
* normalizing factor - The normalizing factor
* normalizing type flag - Should the data be normalized by multiplication or division by the normalizing factor? - ASCII 77 ('M') Multiply or ASCII 13 ('D') Divide
* scaling factor type flag - ASCII 69 ('E') indicates exponent and ASCII 32 (' ') indicates value
* supported chart type flags - 10 Flags indicating which types of chart are appropriate for the dataset
* default display method - The default type of chart to use for the dataset (see chart types below)
* colour set - The Colour set to use for the chart (not sure how to interpret this - notes say "BBC Colours")
* data points - see below

### Chart and variable labels
The 25 bytes of 'number of dimensions/variables' each represent a possible variable (if non-zero) - and the non-zero value represents the number of dimensions available.  So for example, the variable 'YEAR' might have 4 dimensions '1980', '1981', '1982' and '1983'.  The exceptions are the first 2 bytes of the 25, which seem to have no meaning; the variable dimensions start at byte 2.

The non-zero value gives the number of labels available, not including the label header; so, following the example above, the value for the years variable would be 4, but there would be 5 labels:

    YEARS, 1980, 1981, 1982 and 1983.

In addition, before the variable dimension labels begin, there are 3 chart labels.

Each label is a BCPL string of 42 characters (a fixed length field in the record), the first byte gives the length of the string and the last byte of the string is the abbreviation used by the charting software ("A", "B", etc.). Note that chart labels and variable labels do not have abbreviations (only the actual dimension names do).

As this is very confusing(!) here is some sample debug showing the header and labels being decoded:

```
Dataset header:
Debug: numberOfVariables = 3
Debug: Variable #0 (byte 2) has a dimension of 2
Debug: Variable #1 (byte 3) has a dimension of 7
Debug: Variable #2 (byte 4) has a dimension of 2
Debug: dataAreaByteOffset = 798
...
Debug: Chart label 0 is "ULSTER DEFENCE REGIMENT:NORTHERN IRELAND"
Debug: Chart label 1 is "U.D.R. MEMBERS"
Debug: Chart label 2 is ""
Debug: Variable 0 header is "FULL/PART TIME"
Debug:   Label #0: "A" = "FULL TIME"
Debug:   Label #1: "B" = "PART TIME"
Debug: Variable 1 header is "YEAR"
Debug:   Label #0: "A" = "1978"
Debug:   Label #1: "B" = "1979"
Debug:   Label #2: "C" = "1980"
Debug    Label #3: "D" = "1981"
Debug:   Label #4: "E" = "1982"
Debug:   Label #5: "F" = "1983"
Debug:   Label #6: "G" = "1984"
Debug: Variable 2 header is "SEX"
Debug:   Label #0: "M" = "MALE"
Debug:   Label #1: "F" = "FEMALE"
```

### Chart types
The possible types of charts used to represent the data sets are as follows:

* 1  Simple bar chart
* 2  Back to back bar chart
* 3  Stacked bar chart - not implemented
* 4  Adjusted Back to Back chart - not implemented
* 5  Adjusted stacked chart - not implemented
* 6  Looping Stacked Bar Chart
* 7  Pie chart
* 8  Single line Time Series Line Graph
* 9  Scattergram - not implemented
* 10 Multi-line Time Series Line Graph

### Data points

The data points are sequential and each data point is X bytes where X is represented by the 'datum size' field in the chart header.

The data points are also scaled according to the following chart header fields:

* normalizing factor
* normalizing type flag (multiply or divide)
* scaling factor type flag (exponent or value)

The data point value (after scaling) is based on the status of the two flags:

* multiply / exponent: value = value * 10^normalizing factor
* divide / exponent: value = value / 10^normalizing factor
* multiply / value: value = value * normalizing factor
* divide / value: value = value / normalizing factor

The data points are organised according to the available variables and the dimensions of each variable. The following debug output shows a dataset being decoded into the component data points:

```
Generating data view in table widget
  Dataset name: "CIVILIAN DEFENCE STAFF"
  Primary unit: "STAFF"
  Total data points: 56
  Primary variable: "AREA OF EMPLOYMENT"

DP 0 :  "UNITED KINGDOM (EXCL. ROYAL ORDNANCE) - 1979 - NON-INDUSTRIAL - dataPoint = 1098000.00"
DP 1 :  "ROYAL ORDNANCE FACTORIES - 1979 - NON-INDUSTRIAL - dataPoint = 59000.00"
DP 2 :  "OVERSEAS - 1979 - NON-INDUSTRIAL - dataPoint = 49000.00"
DP 3 :  "LOCALLY ENGAGED - 1979 - NON-INDUSTRIAL - dataPoint = 112000.00"
DP 4 :  "UNITED KINGDOM (EXCL. ROYAL ORDNANCE) - 1980 - NON-INDUSTRIAL - dataPoint = 1078000.00"
DP 5 :  "ROYAL ORDNANCE FACTORIES - 1980 - NON-INDUSTRIAL - dataPoint = 59000.00"
DP 6 :  "OVERSEAS - 1980 - NON-INDUSTRIAL - dataPoint = 48000.00"
DP 7 :  "LOCALLY ENGAGED - 1980 - NON-INDUSTRIAL - dataPoint = 110000.00"
DP 8 :  "UNITED KINGDOM (EXCL. ROYAL ORDNANCE) - 1981 - NON-INDUSTRIAL - dataPoint = 1031000.00"
DP 9 :  "ROYAL ORDNANCE FACTORIES - 1981 - NON-INDUSTRIAL - dataPoint = 58000.00"
DP 10 :  "OVERSEAS - 1981 - NON-INDUSTRIAL - dataPoint = 46000.00"
DP 11 :  "LOCALLY ENGAGED - 1981 - NON-INDUSTRIAL - dataPoint = 109000.00"
DP 12 :  "UNITED KINGDOM (EXCL. ROYAL ORDNANCE) - 1982 - NON-INDUSTRIAL - dataPoint = 982000.00"
DP 13 :  "ROYAL ORDNANCE FACTORIES - 1982 - NON-INDUSTRIAL - dataPoint = 54000.00"
DP 14 :  "OVERSEAS - 1982 - NON-INDUSTRIAL - dataPoint = 45000.00"
DP 15 :  "LOCALLY ENGAGED - 1982 - NON-INDUSTRIAL - dataPoint = 107000.00"
DP 16 :  "UNITED KINGDOM (EXCL. ROYAL ORDNANCE) - 1983 - NON-INDUSTRIAL - dataPoint = 963000.00"
DP 17 :  "ROYAL ORDNANCE FACTORIES - 1983 - NON-INDUSTRIAL - dataPoint = 51000.00"
DP 18 :  "OVERSEAS - 1983 - NON-INDUSTRIAL - dataPoint = 42000.00"
DP 19 :  "LOCALLY ENGAGED - 1983 - NON-INDUSTRIAL - dataPoint = 105000.00"
DP 20 :  "UNITED KINGDOM (EXCL. ROYAL ORDNANCE) - 1984 - NON-INDUSTRIAL - dataPoint = 930000.00"
DP 21 :  "ROYAL ORDNANCE FACTORIES - 1984 - NON-INDUSTRIAL - dataPoint = 53000.00"
DP 22 :  "OVERSEAS - 1984 - NON-INDUSTRIAL - dataPoint = 42000.00"
DP 23 :  "LOCALLY ENGAGED - 1984 - NON-INDUSTRIAL - dataPoint = 101000.00"
DP 24 :  "UNITED KINGDOM (EXCL. ROYAL ORDNANCE) - 1985 - NON-INDUSTRIAL - dataPoint = 933000.00"
DP 25 :  "ROYAL ORDNANCE FACTORIES - 1985 - NON-INDUSTRIAL - dataPoint = 0.00"
DP 26 :  "OVERSEAS - 1985 - NON-INDUSTRIAL - dataPoint = 41000.00"
DP 27 :  "LOCALLY ENGAGED - 1985 - NON-INDUSTRIAL - dataPoint = 104000.00"
DP 28 :  "UNITED KINGDOM (EXCL. ROYAL ORDNANCE) - 1979 - INDUSTRIAL - dataPoint = 1085000.00"
DP 29 :  "ROYAL ORDNANCE FACTORIES - 1979 - INDUSTRIAL - dataPoint = 171000.00"
DP 30 :  "OVERSEAS - 1979 - INDUSTRIAL - dataPoint = 15000.00"
DP 31 :  "LOCALLY ENGAGED - 1979 - INDUSTRIAL - dataPoint = 271000.00"
DP 32 :  "UNITED KINGDOM (EXCL. ROYAL ORDNANCE) - 1980 - INDUSTRIAL - dataPoint = 1040000.00"
DP 33 :  "ROYAL ORDNANCE FACTORIES - 1980 - INDUSTRIAL - dataPoint = 159000.00"
DP 34 :  "OVERSEAS - 1980 - INDUSTRIAL - dataPoint = 14000.00"
DP 35 :  "LOCALLY ENGAGED - 1980 - INDUSTRIAL - dataPoint = 255000.00"
DP 36 :  "UNITED KINGDOM (EXCL. ROYAL ORDNANCE) - 1981 - INDUSTRIAL - dataPoint = 998000.00"
DP 37 :  "ROYAL ORDNANCE FACTORIES - 1981 - INDUSTRIAL - dataPoint = 150000.00"
DP 38 :  "OVERSEAS - 1981 - INDUSTRIAL - dataPoint = 13000.00"
DP 39 :  "LOCALLY ENGAGED - 1981 - INDUSTRIAL - dataPoint = 244000.00"
DP 40 :  "UNITED KINGDOM (EXCL. ROYAL ORDNANCE) - 1982 - INDUSTRIAL - dataPoint = 936000.00"
DP 41 :  "ROYAL ORDNANCE FACTORIES - 1982 - INDUSTRIAL - dataPoint = 140000.00"
DP 42 :  "OVERSEAS - 1982 - INDUSTRIAL - dataPoint = 12000.00"
DP 43 :  "LOCALLY ENGAGED - 1982 - INDUSTRIAL - dataPoint = 241000.00"
DP 44 :  "UNITED KINGDOM (EXCL. ROYAL ORDNANCE) - 1983 - INDUSTRIAL - dataPoint = 885000.00"
DP 45 :  "ROYAL ORDNANCE FACTORIES - 1983 - INDUSTRIAL - dataPoint = 134000.00"
DP 46 :  "OVERSEAS - 1983 - INDUSTRIAL - dataPoint = 14000.00"
DP 47 :  "LOCALLY ENGAGED - 1983 - INDUSTRIAL - dataPoint = 233000.00"
DP 48 :  "UNITED KINGDOM (EXCL. ROYAL ORDNANCE) - 1984 - INDUSTRIAL - dataPoint = 825000.00"
DP 49 :  "ROYAL ORDNANCE FACTORIES - 1984 - INDUSTRIAL - dataPoint = 136000.00"
DP 50 :  "OVERSEAS - 1984 - INDUSTRIAL - dataPoint = 14000.00"
DP 51 :  "LOCALLY ENGAGED - 1984 - INDUSTRIAL - dataPoint = 224000.00"
DP 52 :  "UNITED KINGDOM (EXCL. ROYAL ORDNANCE) - 1985 - INDUSTRIAL - dataPoint = 804000.00"
DP 53 :  "ROYAL ORDNANCE FACTORIES - 1985 - INDUSTRIAL - dataPoint = 0.00"
DP 54 :  "OVERSEAS - 1985 - INDUSTRIAL - dataPoint = 12000.00"
DP 55 :  "LOCALLY ENGAGED - 1985 - INDUSTRIAL - dataPoint = 224000.00"

Result for "AREA OF EMPLOYMENT"
"UNITED KINGDOM (EXCL. ROYAL ORDNANCE)" = "13588000.00"
"ROYAL ORDNANCE FACTORIES" = "1224000.00"
"OVERSEAS" = "407000.00"
"LOCALLY ENGAGED" = "2440000.00"
Datasum = "17659000.00"
```

### Notes:
Data is additive when different values recorded in the set of data can be added together to produce a meaningful total.  Data is non-additive when adding up values from the set is not meaningful.
