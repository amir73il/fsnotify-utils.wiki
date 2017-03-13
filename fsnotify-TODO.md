## Bugs
* Avoid SRCU stalls with fanotify permission events ([series](https://marc.info/?l=linux-fsdevel&m=148594595929041&w=2) by Jan Kara)

## Features
* Support _filename events_ (e.g. create,delete,rename) with fanotify
* Support [[super block root watch]] with fanotify
* Support add fanotify mark by unprivileged user on directory that user can read
    * User can't open parent by handle, but can compare handle in event to map of handles for watched directories (same role as inotify watch descriptor)

## Testing
* Add more test cases to LTP
* A dedicated testsuite to verify correctness of all corner cases (???)
* Stress testing to catch rare race conditions
    * File gets unlinked while another process generates event on the file
    * Mark gets removed while another process generates event for the mark
    * Group gets removed thus removing all associated marks while inodes with
those marks get unlinked from another process
* Benchmarking testsuite to track VFS performance regressions