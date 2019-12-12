# Devember 2019 - Day 9


## Project - GZipper


A fair amount of work was done today which brings the original prototype of
this code up to almost the area where it is a complete package all on its own.

A fair bit of this was just reorganizing and refactoring the initial code, as
well as making it more "package-like" by adding settings to it to control some
aspects (such as compression levels) along with the integrations with the menu
and command palette.

Also added were some visualization changes; tabs that represent compressed files
will have text in the status bar, and the status bar displays a "Compressing"
message on save to let you know what's happened.

The original functionality remains, but now is more configurable. In particular
where we used to always uncompress a file on load, this is now a configurable
option and when that option is turned off, you must use a new command palette
command to manually unzip the file.

In addition, we also now have the ability to create a one-off gzipped version
of a file, which will create a `.gz` version of the file alongside the existing
file and otherwise make no changes.

Lastly, it is possible to "convert" a file to a gzipped file via a new command,
which will create a gzipped version as above, but also recompresses the current
file whenever it's saved and removes it when its closed.

This all seems to work pretty well, although I did notice near the end of the
development time that doing a `Save-As` on a gzipped file seems to break the
connection between the compressed file and the new one.

That warrants some further investigation so that we can make sure that we do
the right thing when this happens (like breaking our connection or re-creating
the gzipped file under the new name, or such).
