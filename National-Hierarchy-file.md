# Overview
The hierarchy file contains a hierarchical tree of subject headings and is used to navigate the National data.  As well as subject headings the hierarchy file also contains pointers to the names file indicating the 'bottom-level item names'.

In the same file, after the hierarchy records there are a number of cross-reference records (xrefs) which provide cross-reference information to guide a user between related topics.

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
TBA

The following BCPL reads the cross-references:

```
/**
         proc G.NT.SHOW.XREFS (read.flag)
              ---------------
         Reads the xref records, a set of Item Names File record
         numbers, regardless of 'read.flag' and then displays the
         first page of cross reference items.  Beware of the
         buffer-sharing activities of this routine, specifically
         the definition of m.nt.xrefpos: see the header 'nthdr'.
**/
AND g.nt.show.xrefs (read.flag) be
$(
   if read.flag do
   $(
      let p32 = vec 1      // for unpacked xref list offset
                           // NB!! m.nt.xrefpos must be a word multiple
      let read.to = g.nt.thes.data + m.nt.xrefpos/bytesperword
      let bytes.to.read = ?
      // determine address of xref list
      g.ut.unpack32 (g.nt.thes.data, m.nt.xref, p32)
      // read length of xref list into memory and check for oversize
      g.dh.read (g.nt.thes.handle, p32, read.to, 2)
      g.nt.s!m.nt.num.xrefs := g.ut.unpack16 (read.to, 0)
      if g.nt.s!m.nt.num.xrefs > m.nt.maxxrefs do
      $(
         $<DEBUG
         g.sc.ermess ("WARNING %N xrefs: limit is %N",
                                         g.nt.s!m.nt.num.xrefs, m.nt.maxxrefs)
         $>DEBUG
         g.nt.s!m.nt.num.xrefs := m.nt.maxxrefs
      $)
      bytes.to.read := 2 + g.nt.s!m.nt.num.xrefs * m.nt.xref.rec.size
      // read list of xref item record numbers into memory
      g.dh.read (g.nt.thes.handle, p32, read.to, bytes.to.read)
   $)
   // show first page
   g.nt.s!m.nt.xref.page.no := 1
   g.nt.show.xref.page (read.flag)
$)
/**
         proc G.NT.SHOW.XREF.PAGE (read.flag)
              -------------------
         Much the same as 'g.nt.show.items', but with the
         following special features:
         * displays the page of cross refs specified by local
         static 'm.nt.xref.page.no';
         * bases its line numbers on the number of items in the
         REAL bottom level items screen, as seen just before
         'Cross Ref' was selected from the menu bar.
**/
AND g.nt.show.xref.page (read.flag) be
$(
   let s = g.nt.thes.data
   let soff = ?
   let d = g.nt.item.data
   let doff = 0
   let first.xref = ?   // first of page: 0, max.items, max.items*2,...
   let last.xref = ?    // last of page
   let xref.list.base = m.nt.xrefpos + 2     // skip 2-byte length
   let lineno = ?       // actual number to be shown
                        // based on number of non-xref items for this term
   show.header ()                   // show the heading for this term & level
   g.nt.s!m.nt.in.xref := TRUE
   first.xref := (g.nt.s!m.nt.xref.page.no - 1) * m.nt.max.items
   last.xref := g.nt.min (first.xref + m.nt.max.items,
                                             g.nt.s!m.nt.num.xrefs) - 1
   soff := xref.list.base + first.xref * m.nt.xref.rec.size
   lineno := g.nt.s!m.nt.num.items + 1 + first.xref
   // identify addresses of item records; read records; display titles
   for item = first.xref to last.xref do
   $(
      let type = ?
      let recno32 = vec 1
      // only read the record if it is not there already
      if read.flag = m.nt.must.read.data do
      $(
         g.ut.unpack32 (s, soff, recno32)       // unpack item rec number
         g.nt.read.item.rec (recno32, d, doff)  // read the record
      $)
      type := d % (doff + m.nt.itemtype)
      // output the title from the item record with its type name
      list.line (lineno, type.name (type), d, doff + m.nt.itemname)
      lineno := lineno + 1
      soff := soff + m.nt.xref.rec.size
      doff := doff + m.nt.NAMES.rec.size
   $)
   // set number of highlightable lines on screen
   g.nt.s!m.nt.num.lines := last.xref - first.xref + 1
$)
```
