# Overview
The data file contains a number of different record types:

* Essay records (Text)
* Picture set records (Pic.)
* Chart data set records (Data)
* Mappable data set records (Maps (Gmap and Amap))
* Walk records (Walk)

Also (possibly - need to confirm):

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
# Supported record types
Please click on the following links for details of the supported record types in the National data file:

* [Essay records](National-Data-file-essay)
* [Picture set records](National-Data-file-pictureset)
* [Chart data set records](National-Data-file-dataset)
* [Mappable data set records](National-Data-file-mappableset)
* [Walk records](National-Data-file-walk)
