# Devember 2019 - Day 11


## Project - GZipper


This was a bit of a hard fought victory even though I've done this sort of thing
previously, but our code for compressing and uncompressing files is now done in
a background thread so that we don't hang the Sublime Text user interface while
we're doing it.

The main driving force behind this change is that although it's possible to
handle events like a save or load event asynchronously, commands are always
synchronous and we need to use commands for some things in our plugin.

For background, there are two threads running in Sublime at any given moment;
the `main` thread and the `async` thread. These are threads that are provided
by Sublime and used to run commands and event handlers, but we're also free to
create our own threads as well as needed.

The `main` thread is where commands and synchronous events are executed. Commands
need to be synchronous because they can modify the buffer, and they generally
want to do that based on the current state. So allowing multiple commands to
run in parallel or to run out of order is a recipe for disaster.

The `async` thread is where the asynchronous versions of events are triggered,
such as `on_load_async` or `on_post_save_async`. These events work the same as
the synchronous counterparts, but they execute in the `async` thread instead of
the `main` thread.

The big distinction here is that the `main` thread is also used by Sublime to
service user input, handle notifications from the file system that files are
changing, redraw the screen and so on. So it's entirely not a good idea to take
a lengthy operation in a command or in a synchronous event because in doing so
you block the entire application.

For this reason, when handling an event you generally want to either do a
tiny bit of work and be done, or you want to use the `_async` version of the
event instead so that it happens in the `async` thread and doesn't block the
user interface.

The Sublime API is thread safe and we're free to create our own threads at will
if we want to. A lot of the time this isn't strictly needed; the API calls
`sublime.set_timeout()` and `sublime.set_timeout_async()` both allow you to
schedule Sublime to invoke a particular callback function at some point in the
future, on either the `main` or `async` threads respectively.

So depending on your needs, you can get something to happen at a later time or
in the `async` thread by using a timeout call to schedule it. For example if
you needed to take a long running action you could
`sublime.set_timeout_async()` with a timeout of `0` to schedule the callback
immediately on the `async` thread.

Something to be wary of here is that you want to be a good citizen in the
ecosystem, so you need to remember that you're not the only plugin that may
want to do something `async` related in the background. If a greedy plugin uses
an async event handler or `set_timeout_async()` and runs for an excessive period
of time, then no other plugins get a chance to run their async code, and some
events are also blocked, which is Bad Mojo.

So cycling back to our changes here, we know that uncompressing or compressing
a file could take some time depending on the size and content of the file and
the compression level chosen. We need to trigger these operations not only from
an event handler but also from a command, and we don't want to be bad citizens
and block things. Hence, we need to spawn off our own thread for these
operations.

The code in today's commits creates a base class for doing background work
which will start itself, run some code, and then invoke a callback so that
whatever started the thread can take whatever actions it needs after the work
is finished. As a part of running the thread, a "spinner" is maintained that
shows an activity indicator in the status bar so that you can tell what's going
on.

A little trick used here is to use `sublime.set_timeout()` with a timeout value
of `0` from the thread in order to invoke the callback in the `main` thread in
Sublime, which is where the other commands are being executed. That makes sure
that the callback happens in line with other work and is a quick way to "move"
the work back to the thread it was started from.

With the base class in place, it's a simple matter to subclass it to do the
work that we need to do to compress and uncompress files and change the call
site so that a thread is spawned.

In practice Sublime is so fast that you generally never notice the spinner or
much of a delay. In order to stress test it I uses a log file from work (the
viewing of which is the use case for something like this) that is in excess of
25MB compressed.

As it transpires, one of the things that Sublime is currently a little sub-par
at is handling of excessively long files, since unlike other editors it has to
spool the entire file in to memory.

In our case that means that the file has to first be loaded into memory as a
gzipped binary file, then uncompressed and reloaded as plain text. During these
file operations Sublime is effectively blocked anyway, so for very large files
we're not gaining a lot except knowing that if anyone complains we know that
it's Sublime's fault and not ours (and Sublime will perhaps fix this in a future
build).

It does leave us being a good citizen in the ecosystem, though.
