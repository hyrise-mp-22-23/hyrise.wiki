# What Every Programmer Should Know About SSDs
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
  * whole block gets erased, valid pages written back to block

## Write Amplification and Overprovisioning
* because of grabage collection, a logial (software) write can trigger multiple physical (flash) writes
  * ratio is called write amplification
  * if 3 logical writes require 4 physical writes, write amplification is 1.33
* high write amplification decreases performance and lifetime
* random writes worse than sequential
* higher memory usage => higher write amplification
  * most SSDs reserve some space to ease this

## Summary
* because of fast SSDs operating system I/O stack is often the performance bottleneck
* [tutorial on coding for SSDs](https://codecapsule.com/2014/02/12/coding-for-ssds-part-1-introduction-and-table-of-contents/)
* [experiments](https://www.cidrdb.org/cidr2020/papers/p16-haas-cidr20.pdf)

# Why mmap is faster than system calls
[(link)](https://sasha-f.medium.com/why-mmap-is-faster-than-system-calls-24718e75ab37)

* quick background on OS, system calls, buffers, IO etc.
* lists reasons why mmap() should be faster
  * no page faults when reaccessing data
  * no additional memory copy necessary when data is in mapped memory
* did experiments comparing syscall and mmap
* mmap is way faster
* explains this behavior comparing CPU operations
* mentions fater (AVX/SIMD) copy function used by mmap() as main reason
* [source](https://github.com/fedorova/pm)

# Are you sure you want to use MMAP in your database management system?
[(link)](https://databasearchitects.blogspot.com/2022/01/are-you-sure-you-want-to-use-mmap-in.html?m=1)

* blog post from one of the authors
* not really something new
* mentions OS evolution has fallen behind hardware
* admits OS controlled IO has some advantages
  * no overhead when a page is mapped
* mentions pointer swizzling as an fast alternatives
  * done by LeanStore and Umbra
  * difficult to implement
  * supports only tree-like data structures
* there should be a mmap-like interface with more control and better performance