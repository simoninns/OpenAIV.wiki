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

The data points are organised according to the available variables and the dimensions of each variable. For example, if there are two variables BOB and YEAR and BOB has 2 dimensions MALE, FEMALE and YEAR has 3 dimensions 1980, 1981, 1982 then the data point sequence would be as follows:

* (MALE)
  * 1980 = x1
  * 1981 = x2
  * 1982 = x3
* (FEMALE)
  * 1980 = x4
  * 1981 = x5
  * 1982 = x6

So the total number of data points for the chart would be = 2 * 3 = 6. 

### Notes:
Data is additive when different values recorded in the set of data can be added together to produce a meaningful total.  Data is non-additive when adding up values from the set is not meaningful.
