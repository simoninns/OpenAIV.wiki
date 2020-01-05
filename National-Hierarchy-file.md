# Overview
The hierarchy file contains a hierarchical tree of subject headings and is used to navigate the National data.  As well as subject headings the hierarchy file also contains pointers to the names file indicating the 'bottom-level item names'. 

# Data structure
The hierarchy file contains fixed length records of 128 bytes each.

* 000: 4 bytes - father
* 004: 2 bytes - pic
* 006: 4 bytes - text
* 010: 32 bytes - title
* 042: 1 byte - bottomflag
* 043: 1 byte - level
* 044: 80 bytes - HDPs
* 124: 4 bytes - xrefs

* father - pointer to parent hierarchical record (or 0 if root)
* pic - unused
* text - pointer to text item address (for level 2 node essay)
* title - a string describing the hierarchy record (1 byte indicating the length of the string, followed by 31 characters (padded))
* bottomflag - A flag indicating if HDPs are hierarchy or names pointers (0 = false, >0 = true)
* level - the level number to which the record belongs in the hierarchy
* HDPs - Hierarchy Descendant Pointers (pointers to either child hierarchy records or names records)
* xrefs - pointer to cross-references

Note: If bottomFlag is false; the record is not at the bottom of the hierarchy, therefore the HDPs are child hierarchy records (otherwise the HDPs are names records).

HDPs are record numbers and therefore must be multiplied by the record length to get the absolute file location.

# BCPL references

Header reference for data structure:

```
// offsets into Thesaurus record in bytes
// see Data Structures Spec.
m.nt.father       = 0   // 4  father record 32 bit offset
m.nt.pic          = 4   // 2  unused
m.nt.text         = 6   // 4  text itemaddress for level2 node essay
m.nt.title        = 10  // 32 for title string: len, 30 chars, pad => BCPL
                        //   string but NOT necessarily 4 byte aligned
m.nt.bottomflag   = 42  // 1  bottom level flag: value 128 => bottom level
m.nt.level        = 43  // 1  level: thesaurus level
m.nt.HDPs         = 44  // 20 * 4 heir. descendent ptrs: 32 bit offsets

m.nt.xref         = 124 // 4 for xref area pointer: 32 bit offset

// size of Thesaurus (=hierarchy file) record in bytes
m.nt.thes.rec.size= 128

// size of a heirarchy descendant pointer
m.nt.HDPsize      = 4
// number of heirarchy descendant pointers
m.nt.numHDPs      = 20
```

The following BCPL reads the hierarchy file:

```
/**
         proc G.NT.READ.THES.RECS (p32, dest, dest.offset,
              -------------------               num.recs.to.read)

         Reads 'num.recs.to.read' contiguous thesaurus records,
         starting at the byte offset in the Hierarchy file given
         by the 32 bit value at 'p32' to the data buffer,
         starting at 'dest % dest.offset'.

         'dest.offset' must be word-aligned (ie. divisible by
         bytesperword without remainder).  The record size is
         defined by the manifest 'm.nt.thes.rec.size'.
**/

let g.nt.read.thes.recs (p32, d, doff, num.recs) be
$(
   $<DEBUG
   if doff REM bytesperword ~= 0 do
      collapse ("thesaurus", doff)
   $>DEBUG
   g.dh.read (g.nt.thes.handle, p32, d+doff/bytesperword,
                                          num.recs * m.nt.thes.rec.size)
$)
```

Show list of descendant hierarchy terms:

```
/**
         proc G.NT.SHOW.TERMS (read.flag)
              ---------------
         Display list of descendant thesaurus terms.
         The terms are displayed as a list with item numbers,
         using the kernel routine 'g.sc.oplist'.
         Contiguous records are read as one large disc access,
         since the VFS access is the rate limiting step, and in
         general the descendents really are contiguous.
         Note that the record for the current term must be in the
         first thesaurus record slot before the routine is
         called.
         If the 'read.flag' is set then the descendent records
         are physically read, otherwise they are assumed to be
         already in store, following on from the heading record.
         This ability to prevent reading of records avoids
         unnecessary rereading of records that were cached and
         are still valid.
         At level 2 only of the thesaurus there may be a 'node
         essay' - a text item pointed to by a 32 bit value in the
         thesaurus record.  If it exists (ie. its pointer is not
         nill = #XFFFFFFFF) then it has the same name as the
         title of the page and appears as the first list item of
         the descendent list with an item number of one.
**/
AND g.nt.show.terms (read.flag) be
$(
   let s = g.nt.thes.data        // word pointer to thes. record
   let hdp.offset = m.nt.HDPs    // offset from 's' to first HDP
   let doff = m.nt.thes.rec.size // put first descendent after its parent
   let lineno = 1                // line number of list item
   show.header ()                // show the heading for this term & level
   g.nt.s!m.nt.in.xref := FALSE
   // if at level 2 & textpointer is non-zero, show header term as text item
   if s%m.nt.level = 2 & ~g.nt.is.nill32 (s, m.nt.text) do
   $(
      list.line (lineno, "Text", s, m.nt.title)
      lineno := lineno + 1
   $)
   // display hierarchy descendent list
   while lineno <= m.nt.max.items do
   $(
      // read and return the number of contiguous terms
      let contig.terms = find.contig.terms (s, hdp.offset, doff, read.flag)
      if contig.terms = 0  BREAK       // no more terms; get out
      hdp.offset := hdp.offset + contig.terms * m.nt.HDPsize
      // output the term title from the descendent record
      while contig.terms > 0 do
      $(
         list.line (lineno, "*S*S*S*S", s, doff + m.nt.title)
         doff := doff + m.nt.thes.rec.size
         lineno := lineno + 1
         if lineno > m.nt.max.items  BREAK      // important check
         contig.terms := contig.terms - 1
      $)
   $)
   // set number of highlightable lines on screen
   g.nt.s!m.nt.num.lines := lineno - 1
$)
```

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

### Node essay
At level 2 only of the hierarchy there may be a 'node essay' - a text item pointed to by a 32 bit value in the hierarchy record.  If it exists (ie. its pointer is not nill = #XFFFFFFFF) then it has the same name as the title of the page and appears as the first list item of the item manes list with an item number of one (i.e. it is always the first presented item).

```
/**
         proc G.NT.SHOW.TERMS (read.flag)
              ---------------
         Display list of descendant thesaurus terms.
         The terms are displayed as a list with item numbers,
         using the kernel routine 'g.sc.oplist'.
         Contiguous records are read as one large disc access,
         since the VFS access is the rate limiting step, and in
         general the descendents really are contiguous.
         Note that the record for the current term must be in the
         first thesaurus record slot before the routine is
         called.
         If the 'read.flag' is set then the descendent records
         are physically read, otherwise they are assumed to be
         already in store, following on from the heading record.
         This ability to prevent reading of records avoids
         unnecessary rereading of records that were cached and
         are still valid.
         At level 2 only of the thesaurus there may be a 'node
         essay' - a text item pointed to by a 32 bit value in the
         thesaurus record.  If it exists (ie. its pointer is not
         nill = #XFFFFFFFF) then it has the same name as the
         title of the page and appears as the first list item of
         the descendent list with an item number of one.
**/
AND g.nt.show.terms (read.flag) be
$(
   let s = g.nt.thes.data        // word pointer to thes. record
   let hdp.offset = m.nt.HDPs    // offset from 's' to first HDP
   let doff = m.nt.thes.rec.size // put first descendent after its parent
   let lineno = 1                // line number of list item
   show.header ()                // show the heading for this term & level
   g.nt.s!m.nt.in.xref := FALSE
   // if at level 2 & textpointer is non-zero, show header term as text item
   if s%m.nt.level = 2 & ~g.nt.is.nill32 (s, m.nt.text) do
   $(
      list.line (lineno, "Text", s, m.nt.title)
      lineno := lineno + 1
   $)
   // display hierarchy descendent list
   while lineno <= m.nt.max.items do
   $(
      // read and return the number of contiguous terms
      let contig.terms = find.contig.terms (s, hdp.offset, doff, read.flag)
      if contig.terms = 0  BREAK       // no more terms; get out
      hdp.offset := hdp.offset + contig.terms * m.nt.HDPsize
      // output the term title from the descendent record
      while contig.terms > 0 do
      $(
         list.line (lineno, "*S*S*S*S", s, doff + m.nt.title)
         doff := doff + m.nt.thes.rec.size
         lineno := lineno + 1
         if lineno > m.nt.max.items  BREAK      // important check
         contig.terms := contig.terms - 1
      $)
   $)
   // set number of highlightable lines on screen
   g.nt.s!m.nt.num.lines := lineno - 1
$)
```