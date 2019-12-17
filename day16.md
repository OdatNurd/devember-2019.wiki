# Devember 2019 - Day 15


## Project - YouTuberizer


It's days like this, where I actually sit down to write some code which up
until now has been purely theoretical that I remember just how much I hate
anything web related in general, and anything that uses dependencies in
particular.

To get this out of the way ahead of time, we have currently some sample code
(not written by me) which, when loaded into Sublime after a lot of extra
outside work, will open a web browser to get you to log into your account and
verify that you want to provide permissions, then produce a list of videos into
the console.

This is not without it's problems; in particular it doesn't cache anything, so
every run requires you to log in again. It also is assuming that it's a console
application so it hangs until you log in, and since it's currently just in the
top level of a Sublime plugin, it will also hang Sublime as well.

As far as I can see from looking at the documentation, because I want
information about a specific channel (i.e. my own, in this case) I can't use
the standard API key method of accessing the data because the data I want isn't
available that way; thus the OAUTH2 flow is what's needed here.

This was a gigantic PITA to set up because everything in the Google console
(including the wizard) assumes you already know everything there is to know
about OAUTH2; thus the help is most decidedly not at all helpful. Among other
things this required that I set up a TXT record on my domain so that I could
verify that I owned it.

As things currently stand this is not entirely useful because anyone that tries
to log in will be told that the application is not verified; verification of
the app can take several weeks and apparently also possibly a security audit
that  could in fact be extremely expensive. Possibly there is a way to do
something like this privately, but I'm not currently sure. Still, this is a
work in progress.

Getting back to the sad sentences in the first paragraph, I decided that the
quickest way to set something like this up would be to use the client libraries
created by Google for doing all of this stuff, which is sort of a hell unto
itself because it requires installing several libraries, which each also require
several libraries, and installing dependencies in Sublime at all is a not-
inconsequential task.

Ultimately for expediency I used a virtual environment and `pip` to install the
libraries, then copied them to the appropriate location inside of Sublime so
that it could be seen, which on the whole worked remarkably well. I think this
could all be crammed into one Sublime dependency, which would make management
easier since currently dependencies can't declare dependencies on other
libraries.

Since this counts as a success and we actually have a base to work from now,
we can proceed in the coming days to dig more into this abstraction library to
see how to get the most out of it for what we're doing, see if we can cache the
results of the login and re-use them, only asking again as needed, and so on.


---


Just to keep a record of the general steps that I had to take in order to get
this running (since it was a rather epic 2 hour session to get something
working), the overall is:

  * Referring to <https://github.com/googleapis/google-api-python-client> I
    set up a Python virtual environment and installed the required libraries,
    then copied the contents of the `site-packages` folder into my Sublime `Lib`
    folder so that the libraries would be available to plugins.

  * Put the sample code from <https://github.com/youtube/api-samples/blob/master/python/my_uploads.py>
    into a plugin, along with a slight modification to use the local server
    flow instead of the console flow, since there is no input mechanism directly
    without more work.

  * Created a project in the Google developer console and added the YouTube Data
    API v3 to it

  * Added my domain as a trusted domain, which involved adding a specific
    TXT record to the domain record, which google looks at to verify that you
    own the domain.

  * Set up an OAUTH2 credentials, which required setting up the user facing
    consent screen (using the domain provided to identify the project) and
    adding in the required scopes for getting the data

  * Manually jigger the test code to run when the plugin loads (`__name__` is
    not `__main__` in a Sublime plugin), use the browser to log in, and then
    see the results in the console.
