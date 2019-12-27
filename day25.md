# Devember 2019 - Day 25


## Project - YouTuberizer

This is another devlog being written the day after, although technically
speaking I'm actually writing it on the day the code was written because like a
fool I got on a roll with coding and by the time I realized it, it was
midnight. I paid pretty dearly for that today, and you may notice looking at
the repository that the commit tagged as day 25 is dated the 26th; I subscribe
to the policy that it's not a new day until I go to sleep.

In the interests of not wasting a bunch of time here, lets cut to the chase; I
finally discovered what the problem with out requests was by going back a step
to try and see what could possibly be different between the working version and
the not working version, since the two of them seemed to be identical.

As it turns out they were identical, and in fact the original version of the
code does not work at all (despite the fact that I'm pretty sure that it did
because I captured a gif of it working to post on twitter).

Once that realization was made, a closer inspection showed that there was an
argument missing in a call, and since they're all positional it moved
everything back one. As luck would have it, that put an argument that was
holding a URL into the slot of another argument that was supposed to represent
a URL, ensuring that I went mildly insane with it's chattering about how that
URL was not absolute when it in fact never had been.

With all of that nonsense out of the way, the remainder of the evening was
spent in actually implementing the code to get our requests working. That
included fixing up our caching mechanism a bit and adding a new class.

The first important step here was to realize that although simple requests like
`authorize` or `get_upload_playlist` just take an action and return a value,
some, like `get_playlist_contents` require you to provide an argument that is
the ID of the playlist to get; that messes up our caching scheme a little bit.

Previously just the name of the request was used as the cache key, but that
doesn't help that much if you can get the contents of several different
playlists because the first time through it would cache the results and then on
remaining requests it would just return back the previous value.

So it seems like the whole request both needs arguments (which was not a thing
yet) and also needs to cache based on the request as a whole. The more obvious
solution to that would be a dictionary because it allows free association of
arguments and values. However, dictionaries can't be hashed because they're
mutable, and so they can't be used as dictionary keys.

What we've done (and maybe this is a giant hack, I'm not sure) is make a
subclass of `dict` called `Request`, and implement the `__hash__` and `__eq__`
methods on it by converting the dictionary contents into a `tuple` for hashing
purposes. That way two dictionaries with the same keys and values will hash out
and compare as equal.

With that in place the caching code was modified to cache on the whole request
object, which means that a request can contain any arbitrary arguments we like,
and multiple calls with the same request will return the same value back from
the cache.

The last thing done (and this is what pushed us over the midnight mark) was to
rework the existing sample command to use the new API; this drops the code from
dozens of lines to enough to fit nicely on the screen.

It's still a little bit gross looking and doesn't account for errors, but we're
making real leaps and bounds on functionality here.
