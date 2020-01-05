# Overview
The essay file contains the collection of text-essays included in the National data.

# File name
The essay file is split into two data files named "DATA1" and "DATA2".

Due to the split file there are two name item-types, 6 and 7.  6 points to essays in DATA1 and 7 points to essays in DATA2.

# Data structure
This is just cut and paste... need to complete
The names file contains fixed length records of 36 bytes each made up of the following fields:

* 00: 31 bytes - itemname
* 31: 1 byte - itemtype
* 32: 4 bytes - itemaddress

Each field represents the following information:

* itemname - a string describing the item
* itemtype - the type number of the item (see below)
* itemaddress - the address of the item (the file to which the address points depends upon itemtype) 

Note: itemname is a BCPL format string.  The first byte indicates the length of the string and the remaining bytes contain the string itself.