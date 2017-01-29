## 2017-01-29 

Threw together a super simple music-library class in https://github.com/hypermodules/music-library that scans and cleans up missing files.  It uses leveldb and some indexing wrappers and is pretty crappy, but should at least help quickly recall a list of pre-scanned metadata objects for quickly populating the library view.  

A few points of concern:

- The metadata library is good, but not great.  It comes along with artwork which slows things down like crazy.  Maybe investigate how to turn that off.
- Leveldb is a massive yack shave for what should be a fairly conventional process of sorting things according to row properties.  I've started reading about SQLite via http://shop.oreilly.com/product/9780596521196.do and http://www.informit.com/store/effective-sql-61-specific-ways-to-write-better-sql-9780134578897

>BAC