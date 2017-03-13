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

The patches are available [here](https://github.com/amir73il/linux/commits/fanotify_sb).