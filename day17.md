# Devember 2019 - Day 17


## Project - YouTuberizer

> Massive apologies; this devlog for Day 17 is being written late in the
> evening on Day 18. Last night I stayed up long past my bedtime to get the
> code working and today has been a busy day of completing Christmas chores
> and looking after the dog, who was recovering from being anesthetized and
> was very groggy, uncoordinated and out of it (he's doing well, though)

At the end of yesterday's coding session we had a working bit of code that
could log the user into their YouTube account, authorize access, and then
download the list of uploaded videos on the channel and display it in the
console. This all worked, but was pretty horrible in a few fundamental ways.

The first of those is that the sample code was originally intended to be a
standalone Python application, so for testing purposes I massaged it a bit so
that it would execute every time the plugin loads.

This is highly undesirable because:

  * You should never do anything lengthy during a plugin load (or in a command
    or event handler) because it blocks Sublime's UI; requesting access to an
    OAuth protected resource could be a dictionary definition of "lengthy" in
    this case.

  * The code only works once; when you start Sublime or when you modify the
    code and Sublime reloads the plugin; in either case this is less than
    desirable

  * The credentials are not saved anywhere, so you need to provide access every
    time you reload the plugin (or every time you restart Sublime).


Thus the goal of the evening was to fix some of those to make things less
stupid, and in that we got 66.66% of the way there; the 33.67% that's still
stupid is how we get around taking the lengthy operation, which is to run it in
the async thread so that it doesn't block the UI (at the expense of stopping
anything else that needs that thread, like some event handlers)

The first (and most laborious) of the tasks was to get the thing caching the
returned credentials somehow so that you're not forced to log in and provide
access every time you want to do something (including after a plugin reload,
which is kinda mandatory for plugin development/debugging).

I must admit that I spent what might be an obscene amount of time chasing this
one, because one set of documentation mentioned that there was a `Storage`
class whose job it was to do this, which apparently ***used*** to be the case
but no longer is.

Thus I ended up spending a lot of time re-investigating the various flows in
OAuth2 to understand them better, and in the end I determined that I could
create my own credentials object based partially on the information in the
`client_id.json` file and partly on the results of a login.

So the first thing implemented was the ability to cache part of the requested
credentials into a package in the Cache folder, so that it can be re-used later
on. The code is now smart enough to try to do that, and fall back to the
original mechanism (and cache the results) if the information is missing or
invalid somehow.

Once that was in place it was a simple matter to rework the existing code from
being some top level plugins that dump information to the console into an
`ApplicationCommand` that displays a quick panel and does something with the
results; in these sorts of cases often the Sublime end of things is the easier
one to pull off due to familiarity.

There's not much else to say here on that topic except that the choice for an
`ApplicationCommand` is due to the fact that Sublime will only ever create a
single instance of an `ApplicationCommand` class (as opposed to creatin an
instance of a `WindowCommand` for every `window` and a `TextCommand` for every
`view`). Thus we can handily use an instance variable to keep track of the
created object for us, which streamlines things even more.

We're still left with a couple of problems here. One of them is that the code
is still abusing the `async` thread, and that has to change because I don't want
to be responsible for someone's event handlers not triggering because someone
made a YouTube request and then closed the browser without completing the
request (leaving the local end handing).

The other problem, such as it is, is what to do with the `client_id.json` file
that the Google developer console gave me when I set everything up initially
the day before.

One of the fields in that file is named `client_secret`, which engenders the
idea that one would, you know, keep it a secret. The file also seems to be
contain the information needed for an application to request access and appear
to be our application. Thus it seems kind of tricky to presume that you should
keep this file secret so that nobody else knows. At the end of the day before,
the file was in the `.gitignore` file to stop it from appearing in the repo.

So the question then becomes, how the hell is your application supposed to be
able to talk to the server if it needs that data but it's not supposed to be
shared with anyone? Is everyone that uses the application supposed to set up
their own project on Google and plug their own file in or something?

In the end I decided to include it in the repository if for no other reason
than once we get something up and running, I can deactivate this particular
project in the console, but in the meantime it provides a picture of what the
file the code is accessing looks like, since for learning purposes that seems
like a good idea indeed.

Additionally, from what I've been able to see there are two different ways for
the authentication flow to happen, depending on the type of application that
you are. If you're a Web application (running on some server somewhere) then
you can (and should) keep the client secret a secret from everyone. This is
possible because anyone accessing your web application is just receiving page
data and can't get at the source of the files (generally speaking) to get the
secret and be able to impersonate you.

On the other hand in an Installed application, one would assume that it's
utterly impossible to pack the secret into the application in a way that would
stop it from being leaked somehow (hackers are a determined bunch, for example)
and thus everyone with a copy of the application would have access to the
information needed to pretend to be your application.

In fact, in the documentation for [google-api-python-client](https://github.com/googleapis/google-api-python-client)
when discussing using OAuth 2.0 for Installed Applications it states:

> The client ID and client secret obtained from the API Console are embedded in
the source code of your application. In this context, the client secret is
obviously not treated as a secret.

So that sounds about right; based on my understanding there's something
inherently magic about the whole process that makes it safe to do this. On the
other hand, further down [on the same page](https://github.com/googleapis/google-api-python-client/blob/master/docs/oauth-installed.md)
in the section of Creating application credentials, it says:

> **Important:** Do not store the client_secrets.json file in a publicly-
accessible location, and if you share the source code to your application—for
example, on GitHub—store the client_secrets.json file outside of your source
tree to avoid inadvertently sharing your client credentials.

Soo.. I should be embed the client secret in the code of the application, but
also not share the secret?

Clearly I'm missing something vital here (or perhaps there is a big disconnect
further upstream because the library clearly states that it does not support
Python 2.7 but the sample code is Python 2 code and not Python 3); perhaps
something as simple as it saying that I should have gotten a
`client_secrets.json`  file but I got a `client_id.json` file instead.

Regardless, since this is just a temporary project that's going to be completed
fairly soon, I'm rolling with it for the time being.