# Overview
The essay file contains the collection of text-essays included in the National data.

# File name
The essay file is split into two data files named "DATA1" and "DATA2".

Due to the split file there are two name item-types, 6 and 7.  6 points to essays in DATA1 and 7 points to essays in DATA2.

# Data structure
This is just cut and paste... need to complete
The names file contains fixed length records of 36 bytes each made up of the following fields:

* 00: 31 bytes - itemname
* 31: 1 byte - itemtype
* 32: 4 bytes - itemaddress

Each field represents the following information:

* itemname - a string describing the item
* itemtype - the type number of the item (see below)
* itemaddress - the address of the item (the file to which the address points depends upon itemtype) 

Note: itemname is a BCPL format string.  The first byte indicates the length of the string and the remaining bytes contain the string itself.

# BCPL notes

```
   m.ne.scaplen   = 30   // no. of chars in shortcaption
   m.ne.lcaplen   = 39   // no. of chars per line in long caption
   m.ne.capsize1  = 8    // no. of lines in 'long' long captions
   m.ne.capsize2  = 4    // no. of lines in 'shorter' long captions
   m.ne.nolines   = 22   // no. of lines in page
   m.ne.maxtitles = 20   // no. of titles on page
   m.ne.maxpage   = 99   // max. page no on Contents page

   m.ne.dataset.header.size = 28  // byte offset in dataset to picture data   
   m.ne.photo.data.size     = 200 // bytes      
   m.ne.page.no.offset      = 228 // byte offset in dataset to no. of pages  
                             
   m.ne.article.title.offset = m.ne.page.no.offset + 2 // see data struct spec.
   m.ne.title.size = 30  // bytes in a title   
   m.ne.phosize    = 25  // no. of picture data chunks in the photo area
   m.ne.rsize      = 8   // byte size of a photo data record
```

and some more...

```
/**
         G.NE.ESSINI - Initialization routine for National Essay
         -------------------------------------------------------

         INPUTS:

         Direction : Direction of paging through essays.
                     Set to invalid if not paging through essays &
                     only tested if NOT justselected.

         OUTPUTS:

         None

         GLOBALS MODIFIED:

         None


         SPECIAL NOTES FOR CALLERS:

         .......

         PROGRAM DESIGN LANGUAGE:

         Read in no. of pages in the essay
         Read in the page titles
         Initialise globals
         Extract valid titles and store in context
         Move photo data to start of buffer
         IF just selected
         THEN
            show first page of essay
         ELSE
            IF paging backwards between essays
            THEN
               show last page of previous essay
            ELSE
               show first page of next essay
            ENDIF
         ENDIF
**/


LET g.ne.essini(direction) be
$(
   let ptr   = vec 1
   let bytes.to.read = ?
   let IAL, IAH = ?,? // components of the item address
   let data.file = ?          

   // this sets flag to show which data file our stuff is in
   // and also tidies up our own copy of the item address
   // Only has to be done when a new essay is being displayed
   //        
   IAL := g.ut.get32( g.context+m.itemaddress, @IAH ) // extract address
   g.ne.s!m.ne.text.is.data2 := (IAH & #x8000) ~= 0   // set flag
   IAH := IAH & #x7FFF                                // strip top bit
   g.ut.set32 (IAL, IAH, g.ne.s+m.ne.itemaddress )    // and save it

   data.file := g.ne.s!m.ne.text.is.data2 -> g.ne.s!m.ne.D2.handle,
                                             g.ne.s!m.ne.D1.handle

   // find the number of pages in the essay   
   // 
   g.ut.set32( m.ne.page.no.offset, 0, ptr )
 
   // add it to the item address 
   //
   g.ut.add32(g.ne.s+m.ne.itemaddress,ptr)  

   // now read the two byte value   
   // 
   g.ne.s!m.ne.nopages := 0   // initialise value
   g.dh.read( data.file, ptr, g.ne.s+m.ne.nopages, 2 )

   // read page titles and photo data into the buffer
   //               
   // we need to read :
   // 1) the dataset header                                           
   // 2) the photo data
   // 3) the 2 bytes containing the number of pages (again!)
   // 4) npages + 1 page titles
   // ... see On Disc data structures document
   //
   bytes.to.read := m.ne.dataset.header.size +
                    m.ne.photo.data.size + 2 +
                    (g.ne.s!m.ne.nopages+1)*m.ne.title.size

   g.dh.read( data.file,
              g.ne.s+m.ne.itemaddress,
              g.ne.buff,
              bytes.to.read )     

   // initialise private statics
   //
   g.ne.s!m.ne.gone.to.help  := FALSE   // pac 16.12.87
   g.ne.s!m.ne.gone.to.photo := FALSE       
   g.ne.s!m.ne.write.pending := FALSE
   g.ne.s!m.ne.firstinbuff   := m.ne.invalid
   g.ne.s!m.ne.fullset       := FALSE
   g.ne.s!m.ne.at.end        := m.ne.invalid
   g.ne.s!m.ne.photoptr      := m.ne.invalid
   g.ne.s!m.ne.type          := g.ne.buff%1  // second byte of dataset header

   // initialise menubar
   //
   for i=m.ne.box1 to m.ne.box6 do g.ne.s!i := m.sd.act
                                             
   // trap if the data item type is incorrect
   //
   g.ut.trap("NE",1,TRUE,3, g.ne.s!m.ne.type,m.ne.nessay,m.ne.picessay)

   // extract the essay title, and put it as a BCPL string in our buffer
   //                                                                     
   (g.ne.s+m.ne.titlebuff)%0 := m.ne.title.size

   G.ut.movebytes( g.ne.buff,
                   m.ne.article.title.offset,
                   g.ne.s+m.ne.titlebuff,     // n.b. A WORD address
                   1,                         // taking care of length byte
                   m.ne.title.size )

   // now sort out the contents page
   //
   initcontents()     

   // move photo data to start of buffer, stomping on the 28 byte header     
   // 
   G.ut.movebytes( g.ne.buff,
                   m.ne.dataset.header.size,
                   g.ne.buff,
                   0,
                   m.ne.photo.data.size )      

   // finally...display something 
   //
   test (g.context!m.justselected) | (direction ~= m.ne.back)
   then gotofirst()
   else gotolast()
$)
```