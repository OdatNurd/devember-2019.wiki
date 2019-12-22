# Devember 2019 - Day 21


## Project - YouTuberizer

For this evening I only had the minimum hour of time to work on this due to
video production tasks and some other Christmas preparation tasks. As such we
haven't ended up with any actual code written, but after pulling out various
boogie boards and sketching things, I think I have a design for how all of the
bits should fit together.

The general idea of what we're trying to do is move anything that's web request
related out to its own thread because anything that takes non-zero time on the
main UI thread will visibly hang Sublime, which is bad UX.

We're currently doing everything on the `async` thread, which is used to handle
things like `sublime.set_timeout_async()` and async events like
`on_load_async`, which stops us from hanging Sublime but also blocks those
kinds of things from working while we are, which is just bad citizenry.

What we need is a way to have all of our network actions be taken by a
background thread, but still be able to communicate with the thread in order to
tell it to make requests and to get the results of the requests back when
they're done, which we have to assume will be at some point in the future.

We also want to work in some concept of cacheing here because in the general
case the names and video content is probably not changing on a minute by minute
basis, so constantly requesting data from the API is going to be time consuming
(and wasteful, since there is an API limit).

In the design that I've come up with, the three parts of this mechanism are:

    1. The user code (the commands that we're writing)
    2. The Network Thread (for doing all of the requests)
    3. The Network Manager (for interfacing between the two)

From the perspective of the User code, the command will have access to a global
singleton Network Manager, and through the manager it can ask for data. It will
be able to call e.g. `request("requestName", callback)` in order to indicate
that it needs data of a particular type, and it will expect that when the
request completes (in success or failure) that the callback will be invoked so
that it can get at the data/error message. How anything works from there is
opaque to the client code.

From the perspective of the Network Thread, it's sitting watching a queue
waiting for work items to arrive. When they do, it makes the appropriate request
(maybe spawning an extra thread, maybe doing it itself; this is also opaque to
everything else) and once the request is finished, it invokes the callback to
tell the person who asked that it's done.

The magic happens in the Network Manager. When the client code makes a request,
it will provide something that indicates what data is required, and also a
callback. The manager will pass that on to the network thread in the queue, but
it will provide its own callback instead of the one provided by the user code.

Now when the network thread finishes the request and invokes the callback, the
network manager gets told that the request is done, and it can respond by
invoking the callback that the user code provided.

This is all seamless to the outer code, but it means that the network manager
can cache the results of the request internally, such that if the client asks
for the same data again, it can just immediately invoke the callback and hand
over the cached data rather than making the request again.

There's a lot that can be done with a scheme like this. For example the manager
could cache the results to disk so that it persists over invocations (perhaps
expiring after 24 hours or some user configurable time period). The manager can
also keep internal state that allows it to provide data directly without any
callbacks at all.

For example I'm envisioning that something the client code will need to know is
"has the user authorized a YouTube channel yet or not?" so that it can
determine if certain commands should be available or not. In that case we want
to be able to know that ***now***, not at some point in the future; otherwise
we would block the UI in Sublime waiting to see if we should be visible, which
is Bad Stuff.

Instead, imagine that the Network Manager can initialize knowing if the user
has authenticated or not by checking for the presence of the cache file. So it
knows directly if that has happened or not. When commands are made to do an
authorization, since it's sitting in the middle it can determine based on the
data it sees how its state is changing at runtime.

I thought over this design during my morning walk this morning and formalized
how I think it should work (except for the structure of the requests themselves
which is still open to interpretation) and based on how I envision the end
goals and how things should fit together, I'm not seeing any show stoppers in
here that are going to get in the way.

Actual coding on this will begin tomorrow night, although I still have some
scheduled production tasks to take care of so time will be short again. I think
it should only take a couple of days worth of work to get the new code in
place, and then I'll be better able to determine if I'm on the right track or
not.
