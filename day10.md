# Devember 2019 - Day 10


## Project - GZipper


This is one of those Devember days when it took a bit of time to get things
spooled up development-wise; sometimes real life intrudes.

Something that I noticed last night is that doing a `Save as` operation does not
do what you might expect, so I set out to fix that tonight and got the job done.
With these changes I think we're most of the way there on core functionalities
that we might want, and we can work on making it more robust now.

The underlying issue we were having is that if you `Save as` the version of the
text file that is temporarily allowing you access to the gzipped file, the
`view` is re-used with settings intact (only the filename changes).

Since the name of the original gzipped file is stored in the view settings and
the event listener will trigger and recompress the file, this leaves us in a
situation where saving this new temporary file results in the original
compressed file bring updated, which is probably not what one would expect.

I spent a bit of time in the event capture rabbit hole before realizing that
it's not possible to catch the `save` or `prompt_save_as` commands via an event
handler, which is probably because the `on_save` events trigger when the action
actually happens.

So to get around our problem here, the `view` needs to track not only the name
of the gzipped file that was used to create it, but also the name that it had
when it was created.

This allows us to use an `on_pre_save` event handler to notice that our name has
changed and take appropriate action. Here I've decided that the appropriate
action is to remove the previous temporary file (if the setting is enabled) and
and then remove the settings from the current view.

This essentially means that if you open a gzipped file and save-as the result,
you end up with a new version of the file that is no longer tracking the gzipped
version, which I think is what one would expect in this case; you can always
manually trigger the command to make the file compressed.

The remainder of the time was spent in refactoring the code that we're using
to take various actions so that it can be re-used, since there are multiple
commands and event handlers that sometimes need to do additional things.

From here we have a pretty workable solution, so we can now work on making it
more robust, such as putting the temporary files in the temporary directory,
making sure that we don't clobber existing files and making the compression code
check for errors.
