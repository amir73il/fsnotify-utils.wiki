## Motivation
Super block root watch is designed to solve the scalability issues
with inotify recursive watches.

Other operating systems have a scalable way of watching changes on
a large file system. Windows has USN Journal, macOS has FSEvents
and BSD has kevents.

Currently, the only way in Linux to monitor file system _filename events_
(e.g. create/delete/move) is the recursive inotify watch way and
this method scales very poorly for large enough directory trees.
Beyond the exploding probability of a need for full scan, pinning
all directory inodes wastes a lot of memory.

The efforts to merge fanotify took several steps in the direction
of solving the scalability issue, but they did not go all the way
to provide the functionality required to replace inotify.

The fanotify super block watch patch set is meant to fill this gap
in functionality and add the functionality of a root watch.

## Source code
The patches fanotify super block watch patches are available [here](https://github.com/amir73il/linux/commits/fanotify_sb).

The patches are arranged in 4 logical groups, which are denoted by 4 branch heads:

### [fsnotify_dentry](https://github.com/amir73il/linux/commits/fsnotify_dentry)
http://marc.info/?l=linux-fsdevel&m=148198446127338&w=2

### [fsnotify_sb](https://github.com/amir73il/linux/commits/fsnotify_sb)
http://marc.info/?l=linux-fsdevel&m=148224725519139&w=2

### [fanotify_dentry](https://github.com/amir73il/linux/commits/fanotify_dentry)
http://marc.info/?l=linux-fsdevel&m=147612772031987&w=2

### [fanotify_sb](https://github.com/amir73il/linux/commits/fanotify_sb)

