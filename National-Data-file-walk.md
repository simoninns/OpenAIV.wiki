# Walk records

## Overview
The walk records store the required data for the 'Surrogate Walks'.  These are collections of LaserDisc still-frame numbers organised into a compass-point based structure that allows the user to 'walk' around.

## Data structure
TBA

## Notes
```
addr1 = -15
addr0 = -16       // these two slots hold the byte offset of the current
                  // datastructure - addition of 15/7/86
```

```
/**
         The WALK data structure is pointed to by g.nw. This data
         structure is described fully elsewhere. g.nw!ctable
         points to the control table, which contains information
         about the series of views, 1, 2, 3 ... The current view
         is in g.nw!view. For a view, v, the view 45deg. right is
         v+1 if v is not a multiple of 8, otherwise v-7. The view
         obtained by moving forward is given in
         r(g.nw!ctable+2*v), but if this is zero there is nothing
         ahead of v. Hence the next definition of deadend.(view).
**/
/**
         If r(g.nw!c.table+2*v) < 0 the 'next' view is to be found
         in a linked data structure given in the link table.
         nextview.(view) therefore provides the view got by just
         moving forward.
**/
/**
         moveto.(nextview) does the work of placing the user at
         nextview. If we have a gallery type data structure,
         g.nw!m.syslev = 1, and then no icons should be drawn to
         indicate details, otherwise magnifying glasses are drawn
         as necessary.
**/
/**
         readdataset.(o) reads into core the WALK dataset given
         by the double word item at adresses o,o+1. This is
         interpreted as a byte offset down a file F, where:

         F = "GALLERY" if in gallery mode (ingallery.()=true)
         F = "DATA1" if not, and if the offset top bit is unset
         F = "DATA2" if not, and if the offset top bit is set.

         The reading must be done in two parts. First 30 bytes
         are read. The offset to, and length of, the detail
         table are then found. Data is then read to the end of
         the detail table (which ends the data structure).

         Finally there is some fiddling of byte to word offsets.
**/
```

This BCPL reads the walk record:

```
and readdataset.(o) be
$(  let v = vec 1   // to take a double word quantity
    let low, high, p = ?,?,?
    low := g.ut.get32(o,LV high)
    // next line much simplified 15.7.86
    p := g.dh.open(ingallery.() -> "GALLERY",
                   (high & #X8000) ~= 0 -> "DATA2", "DATA1")
    g.ut.set32(low,high & #X7FFF,v)  // 'v' is 'o' without top bit
    g.ut.set32(low,high,g.nw+addr0)  // keep current data structure
                                     // position. (Placed here 18.7.86)
    g.dh.read(p,v,g.nw,60)  // read headers
    $(  let len = r(20)+r(25)*2-60 // len bytes remain to be read
        let sixty = vec 1
        g.ut.set32(60,0,sixty)
        g.ut.add32(sixty,v)  // move v along by 30 BCPL words

        /* The next line gives the only trap in WALK, and is a test that
           the data structure to be read is not greater than the manifest
           m.datasize. There are no traps on WALK to check for the validity
           of the various WALK data structures. */

        g.ut.trap("NW",1,true,3,len,0,m.datasize*bytesperword-60)
        g.dh.read(p, v, g.nw+60/BYTESPERWORD, len)  // read rest
    $)
    g.dh.close(p)
    // pull out main info:
    g.nw!ltable := r(14)/2
    g.nw!ctable := r(16)/2
    g.nw!ptable := r(18)/2
    g.nw!dtable := r(20)/2
    g.nw!m.baseview := r(27)-1
    g.nw!m.baseplan := r(28)
    g.nw!m.syslev := r(29)
    g.nw!vrestore := true      // video needs restoring after data access
$)

(from the NW header file)
vrestore = -7     // set true if video needs restoring
ltable = -8       // g.nw!ltable is the 'link' table
ctable = -9       // g.nw!ctable is the control table
ptable = -10      // g.nw!ptable is the plan table
dtable = -11      // g.nw!dtable is the detail table
m.baseview = -12  // first frame of the views
m.baseplan = -13  // first frame of the plans
m.syslev = -14    // value 1 means 'gallery'
```
