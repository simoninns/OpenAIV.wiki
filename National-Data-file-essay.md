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
