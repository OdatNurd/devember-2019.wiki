# Devember 2019 - Day 8


## Project - GZipper


This is another one of those Devember days where a lot of extra projects going on
(including finalizing the video for Monday) got in the way of doing a ton of
extra work. This is just how it goes sometimes, particularly after staying up
past midnight on a previous day.

As such the work done here was mostly spent researching the various ways that
one could un-gzip a file using pure Python code (which thankfully it turns out
is pretty easy) and deciding on how best to detect when a file is a gzipped
file.

A `gzip` file can be detected by extension, although this is not foolproof.
One can also inspect the first bytes of the file to see if it appears to be a
gzip file, though this is also not foolproof.

In the end I decided that initially we'll only handle binary files that have a
`gz` extension. We use the encoding of a file when it's opened to know if it's
binary or not, and then go from there.

A more robust version of this could check the underlying file directly, but at
the moment the plugin is checking every file as it loads, and it seems somewhat
invasive to trigger this for every file and also use extra I/O at the same time.

The initial version after one day is workable, though there is definitely room
for improvement.