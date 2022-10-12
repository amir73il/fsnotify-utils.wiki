## New fanotify features
* Supersede inotify
    * <strike>Support _dirent modification_ events (e.g. create,delete,rename)</strike> (v5.1)
    * <strike>Support file name reporting in events</strike> (v5.9)
    * <strike>Support monitoring a file/directory by unprivileged user</strike> (v5.12)
    * <strike>Support joint MOVED_FROM/MOVED_TO event (FAN_RENAME) in place of inotify rename cookie</strike> (v5.17)
    * <strike>Add fanotify support to [inotify-tools](https://github.com/inotify-tools/inotify-tools/pull/134)</strike>
* Hierarchical Storage Manager (HSM)
    * <strike>Support [[super block root watch]]</strike> (v4.20)
    * <strike>Support evictable ignore marks</strike> (v5.19)
    * Support lookup permission events (e.g. FAN_LOOKUP_PERM)
    * Support _modification permission_ events (e.g. FAN_CREATE_PERM,FAN_DELETE_PERM)

## Testing
* <strike>Add more test cases to LTP</strike>
* Stress testing to catch rare race conditions
    * File gets unlinked while another process generates event on the file
    * Mark gets removed while another process generates event for the mark
    * Group gets removed thus removing all associated marks while inodes with
those marks get unlinked by another process
* Benchmarking testsuite to track VFS performance regressions