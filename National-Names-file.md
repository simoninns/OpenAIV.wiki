# Overview
The item names file contains the bottom-level item names, the type of item and a pointer to the item in another file.

# Data structure
TBA

# BCPL references
File structure from BCPL headers:

```
// offsets into Item record
m.nt.itemname     = 0    // 31 bytes of name
m.nt.itemtype     = 31   // offset of type byte in item record
m.nt.itemaddr     = 32   // 4 for itemaddress: 32 bit

// size of Item record
m.nt.item.rec.size  = 36  //
// size of NAMES item record
m.nt.NAMES.rec.size = 40  // MH 27.7.87
```

The names file is read by the following BCPL:

```
/**
         proc G.NT.READ.ITEM.REC (rec.num32, dest, dest.offset)
              ------------------

         Reads one item names file record, given by its record
         number 'rec.num32' to a data buffer specified by 'dest %
         dest.offset'.

         'dest.offset' must be word-aligned.  The record size is
         defined byt the manifest 'm.nt.item.rec.size'.
**/

let g.nt.read.item.rec (recno32, d, doff) be
$(
   let t32 = vec 1         // item record size, then file pointer

   $<DEBUG
   if doff REM bytesperword ~= 0 do
      collapse ("item", doff)
   $>DEBUG

//   g.ut.set32 (m.nt.NAMES.rec.size, 0, t32)
//   g.ut.mul32 (recno32, t32)       // record number -> byte offset
   g.dh.read.names.rec (g.nt.names.handle, recno32, d+doff/bytesperword, 
                                                           m.nt.NAMES.rec.size)
$)

/**
         g.dh.read.names.rec (handle, rec.no, des.vec, bytes)
         ----------------------------------------------------
         This routine reads 36 bytes from the NAMES record and 
         4 bytes from the TYPE and HIERARCHY data vector and
         combines them into a 40 byte record with the TYPE nibble
         removed
**/

and G.dh.read.names.rec(handle, rec.no, des.vec, bytes) = valof
$(
   let names.ptr = vec 1 // file pointer for the names record
   let h.ptr = vec 1 //pointer to TYPE and HIERARCHY data
   let t = vec 1  
   let t1 = vec 1 
   let bytes.read = 0

   G.ut.set32(bytes-4, 0, names.ptr)
   G.ut.mul32(rec.no, names.ptr)   //get names offset in NAMES file
   bytes.read := g.dh.read(handle, names.ptr, des.vec, bytes-4) 
                  //read from NAMES file
   
   G.ut.set32(2, 0, h.ptr) 
   G.ut.mul32(rec.no, h.ptr) //get TYPE and HIERARCHY record pointer
   G.ut.set32(0, 0, t)
   G.ut.movebytes(G.context!m.hie.ptr, !h.ptr, t, 0, 2)
   !t := !t & #xFFF //get rid of type nibble
   G.ut.set32(128, 0, t1)
   G.ut.mul32(t1, t)
   G.ut.movebytes(t, 0, des.vec, bytes-4, 4) //move in hierarchy record
   resultis bytes.read + 4
$)
```

Show items BCPL:

```
/**
         proc G.NT.SHOW.ITEMS (read.flag)
              ---------------
         Display a page of item names from the bottom level of
         the thesaurus as a list with item numbers.  Item records
         are read one at a time and their titles output as a set
         of list lines numbering from 1.
         The routine has much the same structure as
         'g.nt.show.terms' but since item records are unlikely to
         be contiguous in the Item Names File no attempt is made
         to read them in blocks.
**/
AND g.nt.show.items (read.flag) be
$(
   let s = g.nt.thes.data        // word pointer to thesaurus record
   let d = g.nt.item.data        // word pointer to item record area
   let hdp.offset = m.nt.HDPs    // offset from 's' to first HDP
   let hdp32 = vec 1             // unpacked names file record number
   let lineno = 1                // line number of list item
   // call highlighting routine using dummy parameters (so new value
   // returned is different to old one)
   show.header ()              // show the heading for this term & level
   g.nt.s!m.nt.in.xref := FALSE
   g.ut.unpack32 (s, hdp.offset, hdp32)   // unpack first item record number
   // display hierarchy descendent list
   while ~g.nt.is.nill32 (hdp32, 0) & lineno <= m.nt.max.items do
   $(
      // calculate where the next descendent item record is read to
      let doff = (lineno - 1) * m.nt.NAMES.rec.size //MH 4.8.87
      let type = ?         // item type
      // only do the read if necessary
      if read.flag = m.nt.must.read.data do
         g.nt.read.item.rec (hdp32, d, doff)   // read record
      type := d % (doff + m.nt.itemtype)
      // output the title from the descendent record with its type name
      list.line (lineno, type.name (type), d, doff + m.nt.itemname)
      lineno := lineno + 1
      hdp.offset := hdp.offset + m.nt.HDPsize   // next HDP
      g.ut.unpack32 (s, hdp.offset, hdp32)      // unpack it
   $)
   // set number of items for this thes. term
   g.nt.s!m.nt.num.items := lineno - 1
   // set number of highlightable lines on screen
   g.nt.s!m.nt.num.lines := lineno - 1
$)
```

# Item name types
Within Domesday the 'items names' are various objects that can be displayed and manipulated by the system.  The item types are as follows:

* Gmap - type 1 (data map)
* Amap - type 3 (data map)
* Data - type 4 (chart)
* Plan - type 5 (not used)
* Text - type 6 and 7 (essay)
* Pic. - type 8 (photo)
* Walk - type 9
* Film - type 10

## Gmap
TBA

## Amap
TBA

## Data
TBA

## Plan
TBA

## Text
This is also referred to as an 'Essay item'.
TBA

## Pic. (Picture set)
TBA

## Walk
This is also referred to as a 'Surrogate walk'
TBA

## Film
TBA