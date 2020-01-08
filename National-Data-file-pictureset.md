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
