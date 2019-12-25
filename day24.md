# Devember 2019 - Day 24


## Project - YouTuberizer

As predicted, I only had a little over an hour's worth of time to spend on the
project today; it's been a busy day of finalizing holiday baking, delivering
treats and visiting friends, and all that good stuff. I also feel like I may be
coming down with something (or maybe I just ate too much stuff I should not
have, it's hard to tell) so while I could conceivably have worked a little
longer, I feel like jumping into bed and getting extra rest is a better idea at
the moment.

When I left off on things yesterday, I ended up in a state where I had copied
the code for fetching the playlist ID of a user's uploaded videos, which is
needed to actually collect the video list. Despite the fact that the plugin
worked (and does still seem to work) using that exact code, something about it
now being in its own thread is making it fail.

In particular, while I was fully prepared for it to explode in my face somehow,
the flow of everything seems to be correct, but when YouTube responds to the
request, it now seems to have an issue with the way the request has been made,
even though the code that does it is the same.

This one is fairly perplexing; I spent some time trying to research it online
to no avail (the search terms seem a little too general) and so I had to resort
to poking in the code to see what might be going wrong, but nothing obvious has
come of that.

As such I don't really have any code to show for today since it's all just a
mishmash of `print` statements and shotgun debugging in the underlying libraries
and such (which are not a part of this repository).

We normally have Christmas Eve as our more "Holiday" kind of day, and less so
Christmas proper (which is a day for resting and recovering from all of the
run-up to the holiday season) so I may end up with more time to devote to this
tomorrow, but of course until the time comes it's hard to say.
