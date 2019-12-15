# Devember 2019 - Day 13


## Project - GZipper


Work on this day wasn't as full featured as it could be, as I wanted to get more
done that I actually did. It's at this point in a week that my free time starts
to get lax as I make sure that all of the production of the next video on my
channel is done and ready to roll, plus it's Christmas.

The first thing I did was fix a bug I noticed shortly after the end of the
previous night's coding was done, because the command for compressing a file
was enabling itself for anything that's not a `gzip` file. On the face of it
that sounds correct, but in fact it's wrong because files that have not been
saved are also not `gzip` files, but we can't compress those.

After that was the point where I spent a bunch of time waffling on how best to
proceed. I wasn't particularly happy with the previous day's solution to the
issue of `send2trash` not allowing you to trash files and the setting we added
that let it erase instead.

I went back and forth on trying to be smarter about that and eventually I
decided that perhaps I was being a bit too precious of the user's files on
their own behalf. Perhaps the person using the package would not care one way
or the other to keep the temporary files, so so why to that much bother?

It took a while to decide that was the way to go (after writing and throwing
away a few different tries at how I thought it should work. In the end I
decided that there should be a setting indicating if we should be trashing the
files at all, following on with the setting we already had allowing a fallback
to deleting if needed.

I think that fairly elegantly solves the problem without too much cruft. This
is one of those things where we could probably think of a ton of ways to get a
thing done, but in the absence of any real-world feedback it's hard to say what
would ultimately be best (or what is desired).

With that the time for the night ran out, and I went on to video production
tasks. As a result of that I skipped writing this devlog until now, though the
code was pushed up.
