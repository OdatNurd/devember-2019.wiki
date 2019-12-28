# Devember 2019 - Day 27


## Project - YouTuberizer

Today's foray was mostly research based, and as such there's only one commit at
play here, so lets discuss that.

The crux of the changes made yesterday were to set up some nice abstractions so
that commands that want to request data can focus on actually using the data
and not on the boilerplate code required to ask for it.

I wasn't totally happy with the results of the final changes because it left
every command's `run()` method having to make a call to a method to see if
there is authorization to proceed with the request.

In this code, when that sub-method returns `True`, you can proceed to make the
request; when it returns `False`, you do nothing and behind the scenes the code
asks for authorization and triggers a handler. The handler then does what the
`run()` method would have done had the authorization already been in place.

This works, but is kind of crusty; methods with non-obvious side effects are
not a great idea in the general case, and this also causes code duplication
because the request for the data has to happen in two places.

To fix this the new abstraction code has a `run()` method already defined that
does this heavy lifting; it either asks for authorization, or it directly
triggers the authorization result handler. That leaves the actual command free
to just do what needs doing in the authorization handler.

To pull this off, the `run()` method takes `**kwargs` so that it can eat all of
the arguments the command might get; this does unfortunately lose them. There
are a couple of ways around this, but I'm going to leave the final
determination up to the point where we actually want one of these commands to
take arguments.

The remainder of the time this evening was in research. Part of the OAuth flow
we're using is that we need to trigger an external browser to perform the login
and authorization, and that external authorization needs to trigger a web
request on a local server we start up temporarily so that we can get the token
that we need.

An issue with this is that if the user just decides to go away from the page
without completing, there's no way for the server to know about it, so it keeps
running forever. What's worse, it is now blocking our YouTube thread waiting
for the user to submit a page that they never will.

I did some research into this to see if there's a keen way to handle this
particular thing without doing a super ton of work. It seems like the best
method might be to have a separate thread spin off for doing this auth work,
and culling threads after 5 minutes or so. However I'm not sure what the impact
on the OAuth code would be for that, so more poking is needed.

I also find it a bit annoying that the resulting server can write out a string
but it doesn't set a content type; I would like the result in the browser to be
a nicer lookig result than a string of text, but that is currently not
possible.

We'll be looking into that after solving this other issue (though both may wait
until after Devember).
