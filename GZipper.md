# GZipper

The second project for Devember 2019 is to implement a plugin that will allow
you to transparently (or mostly transparently) load and save gzipped text files
akin to how this works in `vim`.

Essentially the idea is that if you open a `gz` file, the plugin will uncompress
it for you so that you can edit/view, and every time you save the original file
gets recompressed.

This project was started on [Devember day 8](day08).

## Progress

  * [Day 8](day08): Initial version of the plugin; as a proof of concept it does
    what it should, but it could be better.

  * [Day 9](day09): Flesh out the original version into a more complete package,
    including being able to compress files on the fly.

  * [Day 10](day10): Fix some issues related to saving the temporary gzipped
    file and do some generic code cleanup.

  * [Day 11](day11): Make our compression code multi-threaded so that long
    compress or uncompress operations don't lock the user interface

  * [Day 12](day12): Create our temporary output files in a more logical way,
    and shake our fists in rage at how `send2trash` handles files on a different
    mount point under Linux.

  * [Day 13](day13): Ensure that we don't clobber existing files without warning
    and allow the user to specify cleanup operations.

  * [Day 14](day14): Finish up the package documentation and add a command that
    allows you to delete the underlying `gzip` file.
