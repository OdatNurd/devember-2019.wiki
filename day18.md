# Devember 2019 - Day 18


## Project - YouTuberizer

This is another one of those days in which I didn't actually write any code
(well that's not true, I added some print statements and fiddled some things,
but I didn't keep anything, so there is no associated code).

The thrust of things tonight was more research into OAuth2 because that whole
thing yesterday about being told that the secret is not a secret and also that
the secret should be kept a secret seems really weird and vexing to me.

So time tonight was spent going again over the various ways in which OAuth2 can
work (in particular from <https://www.oauth.com/>) in order to try to solidify
my understanding of things, which sort of has and sort of has not.

This is again something that's written based on my somewhat flawed
understanding of how this is all supposed to work, so take this with large
grains of salt and all that business (for example I probably am using the wrong
overall terminology).

From what I can gather, one of the final steps in the normal OAuth flow
involves our end sending off a token we were given, along with our secret, in
order to get the actual access token that can be provided to the actual API
being accessed.

The idea there being that the credentials were given to us (I guess) based on
the notion that our application was the one that was asking, and by providing
our secret we can conclusively say "Yeah, that was us". Hence it's important to
keep the secret a secret, because without it the other end can't prove that
you're you.

For an installed application, the notion that any piece of software that is
physically sitting in the hands of the person that is using it could in any
way guarantee that the secret was somehow provided inside of the application
but can be kept hidden is laughable at best, so it seems like the OAuth2 way
around that is just to.. not use it.

In this case the extra security comes from the notion that in order for the
flow to work, the application has to launch your external browser for you
(or give you a URL and tell you to go there in your external browser), and the
page that is loaded there is what does the actual login process. That adds an
extra layer of security that the app in question can't peek at what you're
entering.

What this all boils down to somewhat is that the secret isn't all that
important to the flow, and the rest of the information needs to be packed into
the app and thus is not secure either.

So I think the ultimate result of the day is that I have determined that what
I thought a couple of days ago is still the same as now. That said probably the
secret should not be included here in the code, but since I'm going to clobber
that set of credentials in favor of a new one anyway, that seems like less of
a burden overall.

With all of this out of the way, we're going to head into tomorrow trying to
replace the `InstalledAppFlow.from_client_secret_file()` code with something
custom instead, so that we don't need that file at all and we can just pack
the data into our plugin code (or at least source it from a package resource so
that we could run from `InstalledPackages`).

Also on the docket (though not for tomorrow most likely) is adding in more
controls and a proper background thread; we want to be able to log in, see
who's logged in, log out, etc so that I don't have to keep manually fiddling
with things.

I also need to do some research to see if there are best practices for caching
the credentials of a user between sessions; I get the feeling that maybe being
in plain text is not where it's at
