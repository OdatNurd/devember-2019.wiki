# Devember 2019 - Day 23


## Project - YouTuberizer

Work this evening was to start the transition of our networking code from being
a dirty hack stealing the `async` thread to having our own thread.

This follows the design laid out in the previous devlog entry, though we're
slowing building up to a complete implementation. Our initial endeavours here
were put the mechanism in place to allow us to ask the `NetworkManager` to make
a request, and get the value in a callback.

We've also included in the current code the ability to cache the results; this
may need a bit of work though. At the moment what we're doing is having the
`NetworkManager` supply it's own callback to the actual networking thread, and
then as a part of its handler it stores the result before firing the user
code's callback.

Currently this is just storing the value if the request was a success, but that
may need to change; perhaps we need to cache everything, or maybe we need to
actively toss out old data if the request fails.

This first round of changes put code in place so that the commands can ask if
the user has authenticated, and it can ask for authentication to happen by
submitting a request; that would either ask the user to select their account or
it would just refresh the token it got in a previous call using the cached
credentials.

This all seemed to work, so I also added in the ability to request that the new
data request forcefully ask for new data even if it had been cached, which also
seems to work (but as above may require some tweaking; maybe it doesn't apply to
all things, like authenticating?)/

I only had about an hour to devote to this so I ended up my time adding in the
ability to fetch the playlist ID of the user uploads, but I had some problems
with it that I could not explain and then my time ticked down.

Time is going to be at more of a premium for the next couple of days at least
due to the holiday season, so likely I will be putting in just an hour's worth
of time on this for a little bit.