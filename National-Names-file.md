# Overview
The item names file contains the bottom-level item names, the type of item and a pointer to the item in another file.

# File name
The names file is named "NAMES".

# Data structure
The names file contains fixed length records of 36 bytes each made up of the following fields:

* 00: 31 bytes - itemname
* 31: 1 byte - itemtype
* 32: 4 bytes - itemaddress

Each field represents the following information:

* itemname - a string describing the item
* itemtype - the type number of the item (see below)
* itemaddress - the address of the item (the file to which the address points depends upon itemtype) 

Note: itemname is a BCPL format string.  The first byte indicates the length of the string and the remaining bytes contain the string itself.

The item types are as follows:

* Gmap - type 1 (Grid-mappable data)
* Amap - type 3 (Areal-mappable data)
* Data - type 4 (Tabular data (chart))
* Plan - type 5 (not used)
* Text - type 6 and 7 (text essay)
* Pic. - type 8 (Picture set (a collection of photographs))
* Walk - type 9 (Surrogate walk)
* Film - type 10 (A short movie)

Note: When a data set is available in both Gmap and Amap formats, the item name of the Gmap version ends with a full-stop.

