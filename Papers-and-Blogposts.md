# What Every Programmer Should Know
[(link)](http://databasearchitects.blogspot.com/2021/06/what-every-programmer-should-know-about.html)

## Drives not Disks
* don't think of SSDs as fast disks
* no moving head -> random read 100 times faster
  * 10 ms vs 100us

## Parallelism
* hard disks have one disk head -> well for sequential accesses
* SSD has dozens or hundreds flash chips which can be accesses concurrently
  * SSD stripe files across the chips at page granularity
    * schedule hundreds of random IO requests concurrently to keep all flash chips busy
    * use multithreading or asynchronous IO
  * SSDs achieve almost the full bandwidth with random page reads

## Writing
* high bandwidth because multiple are flash chips accessed concurrently
* writes 10 times slower than reads
  * 100us vs 1ms
* writes cahed in RAM
  * need to call sync/flush
  * doesn't do anything in datacenters because of USPs
* write occupies a flash chip 10 times longer than read
  * read after write has significant latency

## Out-Of-Place Writes
* SSD blocks consist of hundreds of pages
* NAND flash pages can't be overritten
  * append only
  * page updates are written to new location, old page is invalidated
    * logical and physical page adresses decoupled
    * mapping table stored on ssd, Flash Translation Layer (FTL)

## Garbage Collection
* Because of out-of-place writes SSD will run out of free blocks
  * space of old/invalidated pages must be reclaimed
  * whole block gets erased, valid pages are copied back to block


## Write Amplification and Overprovisioning

## Summary