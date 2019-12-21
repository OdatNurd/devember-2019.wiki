# Devember 2019 - Day 20


## Project - YouTuberizer

The goal for the evening here was to get ourselves set up with some threading
code so that we can get ourselves off of the `async` thread. There was a bit
of work done in that regard, but in the end I got hung up deciding on how best
to arrange for communications.

Overall, the network thread needs to have access to the `youtube` API endpoint
object, since that's what is used to actually make queries. Similarly it needs
to also be in control of asking the user to authenticate when needed.

This makes things a bit complicated because in order to authenticate the user
needs to enter a password; for the moment it's hard coded but that will not
always be the case and so we need to design this with that in mind.

In order to provide separation the current idea that I have is that the thread
will be responsible for operations, but it will rely on instructions from the
outer commands to tell it what to do, which will be done by passing messages in
via a `queue`, since those can be thread safe.

There would also need to be some number of "events" defined that the network
thread can raise in order to signal to outside code that cares the state of
operations, like whether we're logged in or not, or the result of a query
(either success or fail).

That would mean that the onus is on the external commands (or maybe a bridging
class that sits between the commands and the thread) to know the state of
things so that actions can be taken as appropriate (for example you can't ask
for the video list without first asking for authentication).

The code for this evening is pretty scant primarily because as I was writing it
I realized that I hadn't fully solidified in my head exactly the mechanisms by
which this would all work out. So I ended up spending some time thinking about
that, but my time expired before I came to a firm conclusion.

We're heading into the weekend now, which is going to constrain my time to work
on this particular project because video production time is looming and I've
been putting it off until the weekends due to all of the holiday preparation
that has been going on.

My plan is to work on this project into next week as well instead of it being a
single week project, so we're by no means finished here. It's entirely possible
that when all is said and done at the end of Devember we'll still have a
package that does what we're doing right now, but in a more robust version,
but that's fine by me. Devember is about learning, after all.
