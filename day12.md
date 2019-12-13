# Devember 2019 - Day 12


## Project - GZipper


The goal today was to clean up a bunch of the I/O type action in the package;
making sure that our temporary files don't clobber anything, that creating a
new gzipped file doesn't clobber an existing one, and making sure we catch file
errors.

In the end only one of these got done; we generate files into the temporary
directory using `tempfile.mkstemp()` to create the filename for us, which
ensures that it won't clobber an existing file. We ensure that the temporary
file has a name similar to the input file and has the correct extension, so
this is essentially a big wrapper around putting the file in the system
temporary folder and using something other than `_ungz` as a suffix on the file
name.

This was a pretty quick thing to implement; instead of having the code that
wants to uncompress the file determine what name it should use, we instead
leave it to the decompresser to decide and return the filename back. You can
still provide it a file name if you want to uncompress to a specific file,
however.

Where things go wrong is in using `send2trash` to delete a file, at least on
Linux. This library follows the spec in that it tries to select a `.Trash`
folder that is logical and also kept on the same partition as the file that is
being removed, so that it's a simple move operation to put the file into the
trash (or back again later).

For the most part this works, but it has weird edge cases. In my case, my home
directory on my Linux box is mounted from a different physical device than the
root of the file system. Since the system root is at `/tmp` (in the root of the
file system), when Trashing a file `send2trash` tries to create a trash folder
in the root of the drive, and fails miserably.

I spent the remainder of the hour looking for a decent solution to this but it
seems like this is just sort of what you expect to have happen. Various
applications seem to trap the error and offer an alternative mechanism, which
is something that we could do but we'd have to write it ourselves.
Alternatively we could also just configure our system to have a local temporary
directory or such.

I don't like either of those options, so for the time being we trap the error
if it happens and then based on a new setting we either leave the file alone
(for archive/backup purposes) or physically remove it.

It's generally a good idea to clean up after yourself in the `/tmp` folder, but
in this case we're giving the user the chance to make that decision for
themselves, should they want the security of knowing that they have an extra
backup of a compressed file.
