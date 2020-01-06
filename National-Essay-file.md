# Overview
The essay file contains the collection of text-essays included in the National data.

# File name
The essay file is split into two data files named "DATA1" and "DATA2".

The item address is contiguous (as if the two data files were joined one after another), so the right data file has to be chosen (and the address offset adjusted).

The item address is a 32-bit word and is split into two 16-bit words (high-address and low-address).  If the high-address AND 0x8000 is not equal to 1, strip the top bit (high-address AND 0x7FFF), reassemble the 32-bit item address, and use DATA2 as the source file.

# Data structure
The essay file contains variable length records based on the number of pages represented by the record.

* 000: 28 bytes - dataset header
* 028: 200 bytes - photo data
* 228: 2 bytes - number of pages
* 230: 30 bytes - essay title
* 260: 30 bytes * number of pages - page title
* ---: 858 bytes * number of pages - page

Each field represents the following information:

* dataset header - unused
* photo data - unused
* number of pages - the number of page titles and pages
* essay title - the title of the essay
* page title - the title of the page
* page - a page of essay content

Note: the strings for titles and pages are fixed length (i.e. they are not BCPL strings).
