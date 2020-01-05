# Overview
The hierarchy file contains a hierarchical tree of subject headings and is used to navigate the National data.  As well as subject headings the hierarchy file also contains pointers to the names file indicating the 'bottom-level item names'.

In the same file, after the hierarchy records there are a number of cross-reference records (xrefs) which provide cross-reference information to guide a user between related topics.

# File name
The hierarchy file is named "HIERARCHY".

# Data structure
The hierarchy file contains fixed length records of 128 bytes each made up of the following fields:
* 000: 4 bytes - father
* 004: 2 bytes - pic
* 006: 4 bytes - text
* 010: 32 bytes - title
* 042: 1 byte - bottomflag
* 043: 1 byte - level
* 044: 80 bytes - HDPs
* 124: 4 bytes - xrefs

Each field represents the following information:
* father - pointer to parent hierarchical record (or 0 if root)
* pic - unused
* text - pointer to text item address (for level 2 node essay)
* title - a string describing the hierarchy record
* bottomflag - A flag indicating if HDPs are hierarchy or names pointers (0 = false, 128 = true)
* level - the level number to which the record belongs in the hierarchy
* HDPs - Hierarchy Descendant Pointers (pointers to either child hierarchy records or names records)
* xrefs - pointer to cross-references

Note: title is a BCPL format string.  The first byte indicates the length of the string and the remaining bytes contain the string itself.

Note: If bottomFlag is false; the record is not at the bottom of the hierarchy, therefore the HDPs are child hierarchy records (otherwise the HDPs are names records).

HDPs are record numbers and therefore must be multiplied by the record length to get the absolute file location.

At level 2 only of the hierarchy there may be a 'node essay' - a text item pointed to by a 32 bit value in the hierarchy record (text field).  If it exists (i.e. its pointer is not null = 0xFFFFFFFF) then it has the same name as the title of the page and appears as the first list item of the item names list with an item number of one (i.e. it is always the first presented item).

### Cross-references
Cross-references are a list of other hierarchy records that are related to the current record.  The xrefs field in the hierarchy record points to the start of a cross-reference list (if one exists).

The first two bytes at the location indicate how many cross-reference items are available.  Each available cross-reference item is a 4 byte pointer and are stored sequentially one after another.

Note that the cross-references are stored in the hierarchy record file (after the hierarchy records have finished).


