# Devember 2019 - Day 15


## Project - YouTuberizer


This is a project that I've been thinking of working on for a long while now,
and Devember seems like the ultimate excuse to actually work on it (plus as of
now I'm officially on vacation for the remainder of the year, so my day job
will not interfere).

The ultimate goal of this is twofold; firstly, I have a 
[YouTube Channel](https://youtube.com/c/OdatNurd) where I do weekly Sublime
Text tutorial videos, and I often reference them in forum posts for additional
information. So it would be nice to have a list of them readily available from
inside of Sublime, to quickly search by title and get the links needed.

Technically that's something that's easily doable by hand modifying a text
file, but having a plugin do something like this seems like a much cooler idea
overall. Part of the reason for that is the second goal of such a plugin, which
is to help to modify  the metadata of videos.

There are various things I'd like to change about some of the metadata, like
the tags on the videos, the titles, parts of descriptions, etc. Doing this
through the web interface is tedious, but being able to quickly download a
series of video information and batch changes would help immensely.

So for the first day of this project I spent time looking over the developer
information for the YouTube data API to try and get a handle on what it is
that's possible and how it works.

The thing that makes this project sketchy from a quick implementation
perspective is that it requires making web requests, which I'm not familiar
with in the context of Python in general. There is a client library that's
meant to make things easier,  but it seems to rely on Python 3.4+ and Sublime
is currently using 3.3, which is potentially problematic.

Other problematic things include some operations requiring you to be logged
into a YouTube account, and I'm not entirely sure how feasible it is to have
authentication like this in a Python plugin in Sublime, since it may require
more browser action  that we can cobble together. Or perhaps authentication is
also somehow handled by the client library (this is something I did not think
to check until just now)?

I'm torn at the moment between just trying to get some simple requests working
without the client library to get a sense for what's possible or not and trying
to set up the client library as a series of dependencies for Sublime.

The dependency route seems like the easiest from a final implementation
perspective, but one quickly runs into Dependency Hell; making this one package
into a dependency also requires at least two other libraries to also be
dependencies, and I haven't checked to see what _**THOSE**_ depend on, so the
chain could be never ending.

We're going to tuck into doing some actual code fiddling tomorrow, so we'll
know soon enough whether this project is a potential non-starter, or how far
along we may be able to get.

This one has the potential to run out to the end of Devember if things go well.
