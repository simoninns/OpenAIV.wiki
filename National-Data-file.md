# Overview
The data file contains a number of different record types:

* Essay records (Text)
* Picture set records (Pic.)
* Data set records (Data)
* Mappable data set records (Maps)

Also (possibly - need to confirm):

* Walk records (Walk)
* Film records (Film)

# File name
The data file is split into two data files named "DATA1" and "DATA2".

The item address is contiguous (as if the two data files were joined one after another), so the right data file has to be chosen (and the address offset adjusted).

File selection is performed by examining the item address and using DATA2 if the most-significant bit is set.  If DATA2 is used, the high-bit must be stripped in order for the item address to be correct. For example (in C++):

```
qint32 targetFile = 1; // Use DATA1
if (itemAddress & 0x80000000) {
    targetFile = 2; // Use DATA2
    itemAddress = itemAddress & 0x7FFFFFFF;
}
```

# Essay records
## Overview
The essay records contains the collection of text-essays included in the National data.

## Data structure
The essay records are variable length records based on the number of pages represented by the record.

* 000: 28 bytes - dataset header
* 028: 200 bytes - photo data
* 228: 2 bytes - number of pages
* 230: 30 bytes - essay title
* 260: 30 bytes * number of pages - page title
* ---: 858 bytes * number of pages - page

Each field represents the following information:

* dataset header - unused
* photo data - 25 fields of 8 bytes each.  See below.
* number of pages - the number of page titles and pages
* essay title - the title of the essay
* page title - the title of the page
* page - a page of essay content (formatted as 39 characters per line)

Note: the strings for titles and pages are fixed length (i.e. they are not BCPL strings).

## Photo data
The photo data field is 200 bytes.  This represents 25 possible photo references in the text essay (which are linked in order using '[Photo reference]' in the text).  Each entry represents the item address for the photo (note: a 'photo' in this case is a still-frame from the National LaserDisc).

Actual decoding information needs to be added here...

## Page mark-up
The essay pages generally contain ASCII text, however some mark up is supported.  Curly brackets (i.e. "{}") are used to indicate part of the text is a title.  Links to other items are marked using square brackets (i.e. "[]").

For example:

```
{This is an essay header}
[Click me for a photo]
```

# Picture set records
## Overview
The picture set records contain collections of pictures included in the National data.

## Data structure
The picture set records are variable length records based on the number of pictures included in the picture set represented by the record.

* 000: 28 bytes - dataset header
* 028: 2 byte - number of pictures and long caption length flag
* 030: 2 bytes * number of pictures - frame numbers
* ---: 30 bytes * number of pictures - short captions
* ---: 156 or 312 bytes * number of pictures - long captions

Each field represents the following information:

* dataset header - unused
* number of pictures - the number of pictures included in the picture set (and the long caption length flag (see below)
* long caption length flag - 0 = 156 bytes, 1 = 312 bytes per long caption (see below)
* frame numbers - LaserDisc frame numbers for the picture
* short captions - a short description of the picture
* long captions - a long description of the picture (formatted as 39 characters per line)

The number of pictures is 15 bits; the top bit is the 'length of long caption flag', for example:
```
qint32 numberOfPictures = lengthBitAndNumberOfPictures & 0x7FFF;
bool longCaptionFlag = (lengthBitAndNumberOfPictures & 0x8000) ? true : false;
```

# Data set records
## Overview
Data set records are collections of related data that can be represented using charts.  Note that this does not include mappable data sets (data that can be represented geographically); as that has it's own type.

## Data structure
The data set records are variable length records based on the number of variables and the amount of data:

* 000: 28 bytes - dataset header
* 028: 1 byte - number of dimensions/variables
* 029: 24 bytes - unused?
* 054: 4 bytes - offset to data area
* 058: 1 byte - datum size
* 059: 1 byte - additive flag
* 060: 4 bytes - normalizing factor
* 064: 1 byte - normalizing type flag
* 065: 1 byte - scaling factor type flag
* 066: 10 bytes - supported chart type flags (10 flags)
* 076: 1 byte - default display method
* 077: 3 bytes - colour set

Each field represents the following information:

* dataset header - unused
* number of dimensions/variables - Number of variables in the dataset
* offset to data area - The byte offset to the data area
* datum size - Number of bytes per datum in the data area (1,2 or 4)
* Flag indicating if the data is additive (>0) / non-additive (=0)
* normalizing factor - The normalizing factor
* normalizing type flag - Should the data be normalized by multiplication or division by the normalizing factor? - ASCII 77 ('M') Multiply or ASCII 13 ('D') Divide
* scaling factor type flag - ASCII 69 ('E') indicates exponent and ASCII 32 (' ') indicates value
* supported chart type flags - 10 Flags indicating which types of chart are appropriate for the dataset
* default display method - The default type of chart to use for the dataset
* colour set - The Colour set to use for the chart (not sure how to interpret this - notes say "BBC Colours")

## Data structure
TBA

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

# Notes:
```
   // Byte offsets into G.nc.area for variables in dataset header

   m.nc.vars   = 0   // Number of dimensions/variables
   m.nc.datoff = 26  // Byte offset to data area
   m.nc.dsize  = 30  // Data size (1,2 or 4)
   m.nc.add    = 31  // Flag
   m.nc.norm   = 32  // Normalising factor for values
   m.nc.s.f    = 36  // 'M' or 'D' - multiply or divide by norm. fact
   m.nc.sfe    = 37  // 'E' or ' ': exponent or value: scaling factor
   m.nc.dm     = 42  // 10 bytes: list of available display methods
   m.nc.defdis = 52  // Default display method
   m.nc.colset = 53  // 3 bytes: colour set for dataset: BBC colours
   m.nc.labels.b = 56 // Start of label region
```

Data is additive when different values recorded in the set of data can be added together to produce a meaningful total.  Data is non-additive when adding up values from the set is not meaningful.

# Mappable data set records
TBA

## Notes
There is a slight variation on the additive/non-additive distinction with relevance to mappable data. Mappable COUNT data is additive data of the type discussed above, recording the absolute number or amount of a real commodity measured over the area, for example the total number of cars in an area.Mappable RATIO data is non-additive data as described above, recording a relative value, e.g. the number of cars per household in the area.