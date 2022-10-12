## New fanotify features
* Supersede inotify
    * <strike>Subscribe to directory entry modification events (FAN_CREATE,FAN_DELETE,FAN_MOVE)</strike> (v5.1)
    * <strike>Support reporting of file name in events</strike> (v5.9)
    * <strike>Monitoring a file/directory by unprivileged user</strike> (v5.12)
    * <strike>Subscribe to joint MOVED_FROM/MOVED_TO event (FAN_RENAME)</strike> (v5.17)
    * <strike>Add fanotify support to [inotify-tools](https://github.com/inotify-tools/inotify-tools/pull/134)</strike>
* API for [[Hierarchical Storage Manager]] (HSM)
    * <strike>Monitor entire filesystem with [[super block root watch]]</strike> (v4.20)
    * <strike>Evictable ignore marks</strike> (v5.19)
    * Persistent ignore marks (in xattr)
    * Subscribe to lookup permission events (FAN_LOOKUP_PERM)
    * Subscribe to modification permission events (FAN_MODIFY_PERM)
    * Subscribe to directory entry modification permission events (FAN_CREATE_PERM,FAN_DELETE_PERM,FAN_RENAME_PERM)

## Testing
* <strike>Add more test cases to LTP</strike>
* Stress testing to catch rare race conditions
    * File gets unlinked while another process generates event on the file
    * Mark gets removed while another process generates event for the mark
    * Group gets removed thus removing all associated marks while inodes with
those marks get unlinked by another process
* Benchmarking testsuite to track VFS performance regressions