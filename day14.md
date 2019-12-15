# Devember 2019 - Day 14


## Project - GZipper


This is the last day we'll be working on this package (during Devember at least)
so in the spirit of orthogonality the development tonight centered around a
command that could be used to remove a `gzip` file, since we have a command to
create one.

I waffled a bit on how to approach this because there were a couple of ways to
go. On the one hand we could have a command that breaks the association between
the temporary file and the `gzip` file, allowing you to keep editing the file
without recompressing it, and on the other hand we could treat the two files
(`gzip` and temporary version) as a single file represented in two ways.

In the end I decided that there was value in being able to break the
association and keep the temporary file (either for safety reasons or just
because you don't want it to be compressed any longer) but that the workflow for
breaking the association seemed a little weird to me.

What we have then is a command which will delete the `gzip` file and which can
also (based on arguments) also delete the temporary file as well. The command
appears both ways in the command palette so that you could decide to go either
way with it.

As a convenience, there is also a new setting adding that controls what should
happen to the temporary file when the temporary file is deleted. Normally
Sublime will keep such a tab around and show it as modified because the file is
missing.

Our new optional setting tells the plugin to force the buffer to close, which
a user might want at the expense of losing one last second to say "Oh Wait!"
before the data is gone.

With this I think this sample package is more or less complete and fairly full
featured. I'm thinking that we may approach it again as a video series, showing
how I tend to build these sorts of things up, but that's something for the new
year.

In the meantime, we will start tomorrow on a new project. I have a few ideas
for what to do, but at least one of them (the one I'd like to try most) may
well have a couple of days before code actually appears since there is a lot of
research involved.
