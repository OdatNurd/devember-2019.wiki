# Devember 2019 - Day 26


## Project - YouTuberizer

We've made some big strides in our implementation here today. This devlog is
going to be a little shorter than most because it's pretty late again
(midnight) and by and large the features that are outwardly exposed have not
been changed, but internally things look a little nicer.

The pattern of the evening was refactoring and cleaning up; looking for places
where the same code appears in multiple places and trying to make it look a
little nicer.

The first of these is in the `Request` class, which now have a member named
`handler` to specify the name of the method that should be used to handle the
result of that request (on success). If it's not provided, it's based on the
name of the request by default.

There is now a common `YoutubeRequest` class that provides the boilerplate code
that all commands that want to talk to YouTube tend to use, so that it's in
one place (where bugs are easily fixed) and makes the resulting implementation
look a little nicer.

A part of that is a `request()` method that does the work of making a request
with given arguments, and a new `result()` method that is used as the callback
and uses the new `handler` mechanism to determine what method to inform of the
result.

Here if the result was an error, `_error` is invoked, and the base class has an
implementation that reports the error. Otherwise the handler method is invoked
and it can assume success, which makes that code clearer.

Other common code is wanting to be enabled only when the user has authorized,
and to check for authorization and request it if it's not present. With those
refactors in place our previous command looks much cleaner.

We've also implemented a command that triggers just an authorization that only
enables itself when there are no stored credentials, and fixed up the logout
command so that it actually deletes the credentials (and erases the cache too).

As one last cosmetic change, we've made the `NetworkManager` only spin up the
networking thread at the point where the first request is made; that way if the
user isn't using the plugin right away, it doesn't have a thread idling for no
reason; it also makes the console look cleaner.

The next things to do are to log what we're doing to a panel and add in some
extra error handling, as well as making the authorization process a bit nicer.
