# Overview

- Blocking I/O
    - read/write
    - pread/pwrite
    - (delayed write)
    - preadv(2)/pwritev(2)
- Non blocking I/O
    - I/O mulitplexing
    - Posix async I/O
    - scattered read/write
    - Memmory mapped I/O
    - io_uring

# Blocking I/O

- unbuffered I/O → each read or write invoke a system call in the kernel

## read/write

- read data from an open file using `read`
    - Returns: number of bytes read, 0 if end of file, −1 on error
    - number of returned bytes can be less than requested f.e. when EOF is reached
    - read starts at files current offset
- write data to open file using `write`
    - Returns: number of bytes written if OK, −1 on error
    - write operation starts at the file’s current offset.
    - if append option, the file’s offset is set to the current end of file before each write operation

### Advantage

- System automatically reads ahead if sequential reads are detected

## Pread/Pwrite

- atomic seek with `pread`
- atomic write with `pwrite`

### Advantage

- no longer has two interruptable calls lseek and read/write, but instead only one
    - ‘‘position to the end of file and write’’ requires two separate function calls

### Disadvantage

- current file offset is not updated

## (Delayed write)

When we write data to a file, the data is normally copied by the kernel into one of its buffers and queued for writing to disk at some later time. The following functions are provided to ensure consistency of the file system on disk with the contents of the buffer cache

- `sync`is called periodically and queues all modified block buffers for writing. Asynchronously.
- `fsync` is a synchronous call to write the modified blocks to disk
- `fdatasync` is a synchronous call to write the modifiied blocks to disk, but only the data portions, not the files attributes#

### Advantage

delayed writes are less expensive than synchronous writes

## preadv/pwritev

- vector-based versions of pread/pwrite

## preadv2/pwritev2

- allow modifier flags

# Non blocking I/O

Issue an I/O operation, such as an open, read, or write, and not have it block forever. If it cannot complete, then the operation returns immediately with an error stating that  it would have blocked

## I/O multiplexing

- Manage a list of file descriptors that we are interested in (usually more than one descriptor) and call a function that doesn’t return until one of the descriptors is ready for I/O
- Needed functions:
    - `poll`
    - `pselect`
    - `select`
- select
    - Prepares filedescriptors in passed conditions
    - Returns: count of ready descriptors, 0 on timeout, −1 on error
- pselect
    - same as select, only
        - has a higher resolution for the timeout value
        - timeout value is constant
        - has a optional signal mask argument
- poll
    - same as select
        - builds an array of pollfd structures,  with each array element specifying a descriptor number and the conditions that we’re interested in for that descriptor

### Advantages

- no need to do polling on file descriptors

### Disadvantages

- is synchronous →**system doesn’t tell us anything until we ask**

## Posix async I/O

- uses AIO control blocks (`aiocb`) to describe I/O operations
- To perform asynchronous I/O, we need to initialize an AIO control block and call
either the `aio_read` function to make an asynchronous read or the `aio_write`
function to make an asynchronous write
- `aio_fsync` operation returns when the synch is scheduled
- call the `aio_error` function to determine the completion status of an asynchronous read, write, or synch operation
- `aio_suspend` function to block until an operation completes
- cancel them with the `aio_cancel` function

### Disadvantages

from io_uring paper

- not always async
- inefficient - 104 bytes of memory copy, for IO that's supposedly zero copy
- only supports async IO for O_DIRECT (or un-buffered) accesses

from book

- asynchronous I/O compicates the design of our application
    - setup and processing rule provide extra overhead
- recovering from errors can be difficult → one of x async writes fail - what to do?
- if we have multiple buffers to read into asynchronity might actually reduce performance—if the reads are presented to the file system out of order, it can defeat the operating system’s read-
ahead algorithm

## Scattered read/write

- `readv`  (*scatter read*) and `writev`  (*scatter write*) let us read into and write from multiple noncontiguous buffers in a single function call.
    - writev function gathers the output data from the buffers in order
    - readv function scatters the data into the buffers in order, always filling one buffer before proceeding to the next

### Advantages

- reduces number of system calls
- has better performance than multiple write calls

### Disadvantages

- need to manage our own staging buffers
- not a big performance gain when copying small amounts of data

## (readn/writen)

- read and write N bytes of data
- letting these functions handle a return value that’s possibly less than requested
- call read or write as many times as required to read or write the entire N bytes of data

## Memory mapped I/O

- map a file on disk into a buffer in memory so that, when we fetch bytes from the buffer, the corresponding bytes of the file are read
- This lets us perform I/O without using read or write
- use `mmap`  to tell the kernel to map a given file to a region in memory
- change the permissions on an existing mapping by calling `mprotect`
- `msync` to flush the changes to the file that backs the mapping after pages in a shared mapping have been modified
- memory-mapped region is automatically unmapped when the process terminates
- use `munmap`  to unmap a region directly
- Closing the file descriptor used when we mapped the region does not unmap the region
- With mmap and memcpy, we copy the data directly from one kernel buffer mapped into our address space into another kernel buffer mapped into our address space

### Advantages

- with read and write, we execute a lot more system calls and do more copying than with mmap and memcpy
- memory-mapped I/O can be more efficient when copying one regular file to another

### Disadvantages

- have to be careful if the size of the underlying file could change after we map it

**Problem 1: Transactional safety**

→ os can flush dirty pages at any time

→ solution Copy on Write

**Problem 2: Expensive I/O Stalls**

→ reading any page can cause an I/O stall

→ solution OS hints or build own prefetcher

**Problem 3: Error Handling**

→ Corruption of pages cannot be checked

→ SIGBUS Errors can always pop up, you need to handle them → ugly codebase

**Problem 4: Performance issues**

→ Solution: OS-level rewrites NONONO

TLB shootdowns are the biggest problem

**MMAP hat probleme sequentielle Reads zu machen**

## io_uring

- has 3 main system calls
    - setup an aio contect `io_setup(2)`
    - submit IO `io_submit(2)`
    - reap or wait for completions of IO `io_getevents(2)`
- Uses a submission queue (SQ) & completion queue (CQ)
    - SQ holds the requests for IO event
    - CQ holds the results of a IO event
    - application submits event to SQ and asynchronously reads the result from CQ
- Performance:
    - ideally, io_uring is performed within the kernel, since here IO is performed more efficiently
    - otherwise, overhead in systemcalls due to context changes between userspace and kernelspace
    - similar efficiency than regular synchronous IO

Contra

- only for linux, Mac not supported