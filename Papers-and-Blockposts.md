# Papers and Blockposts

## What Every Programmer Should Know
[(link)](http://databasearchitects.blogspot.com/2021/06/what-every-programmer-should-know-about.html)

### Drives not Disks
* don't think of SSDs as fast disks
* no moving head -> random read 100 times faster

### Parallelism
* hard disks have one disk head -> well for sequential accesses
* SSD has dozens or hundreds flash chips which can be accesses concurrently
  * SSD stripe files across the chips at page granularity
    * schedule hundreds of random IO requests concurrently to keep all flash chips busy
    * use multithreading or asynchronous IO
  * SSDs achieve almost the full bandwidth with random page reads
