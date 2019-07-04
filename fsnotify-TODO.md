## Features
* <strike>Support _dirent modification events_ (e.g. create,delete,rename) with fanotify</strike>
* <strike>Support [[super block root watch]] with fanotify</strike>
* Support _dirent modification permission events_ (e.g. FAN_CREATE_PERM,FAN_DELETE_PERM) with fanotify
* Support add [fanotify mark by unprivileged user](https://github.com/amir73il/linux/commits/fanotify_unpriv) on directory that user can read
    * User can't open parent by handle, but can compare handle in event to map of handles for watched directories (same role as inotify watch descriptor)

## Testing
* <strike>Add more test cases to LTP</strike>
* A dedicated testsuite to verify correctness of all corner cases (???)
* Stress testing to catch rare race conditions
    * File gets unlinked while another process generates event on the file
    * Mark gets removed while another process generates event for the mark
    * Group gets removed thus removing all associated marks while inodes with
those marks get unlinked from another process
* Benchmarking testsuite to track VFS performance regressions