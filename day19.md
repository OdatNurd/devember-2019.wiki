# Devember 2019 - Day 19


## Project - YouTuberizer

This was almost a day where no code was written, since I did a whole lot of
research in the course of the evening (and spent longer than I intended because
I didn't get a lot of sleep last night while sheparding the dog through his
recovery).

I achieved two of the three main goals that I had set out for the evening,
which puts us in good standing to get the third one done tomorrow; however I
did end up irrationally angry at things that I either do not understand or
which are terribly broken.

Thing number one was adding encryption to the credentials file that we store
when the user authenticates with Google that we're allowed to view the state of
their YouTube channel. In particular once we get a refresh token, it can be
used to get a new access token, so it seems like it would be a good idea to
not keep it as plain text, which we did initially while testing things out.

This took a fair amount of research to do because it required an encryption
mechanism that was strong but also implemented purely as Python code. Although
it is possible for a plugin to reference native code, you would need to compile
that code for every architecture and platform that Sublime supports, and you
also need to hit the correct ABI requirements for the native code in Sublime
(also taking into account that it's using a really old version of Python as
well).

Since our encryption needs are light, it doesn't seem out of line to include
Python versions of the encryption code. As such this is now in place, so the
credentials file that we create is encrypted when we write it, and unencrypted
when we load it.

The encryption uses a key derived from a PBKDF function (`scrypt`) and a user
password, which is currently hard coded just for the expediency of testing.
Once we have things working as we want, we can tie in asking the user for the
credentials in the input panel.

Thing number two was removing our reliance on the JSON file that includes our
application config, because that gets in the way of us being packaged up as a
`sublime-package` file. On our own we can load the resource as needed, but as
we're using an external library, it will try to pull the file from disk.

This took some poking into the source for the library we're using, but it turns
out that we can easily just swap the class factory method we're using for a
different one and inline the data (though we did remove some redundant fields).

It was at this point that I lost control of the remainder of the evening,
because everything I've read up to now indicates that the `client_secret` is
not used during the Installed Application OAuth2 flow because there's no way to
keep it a secret.

Taking that as read, I did not include the `client_secret` field, and the code
quickly bailed, because it requires that there be one there. I added the key
with an empty string, with a fake ID, and with an older ID that is no longer
being used (in case it was being checked for correctness) all to no avail.

Debugging into the innards of the Google OAuth library, it seems that indeed
their server will indeed reject your request for access without a
`client_secret`. As a result, that field is now inlined.

I went back over everything I read yesterday just to be sure, but I'm still
reading the code as if the `client_secret` is unused, when it very clearly is.
My original assumption was that the `client_secret` is assigned but unused in
this flow, but that one might want to keep it a secret anyway because anyone
with it can appear to be you.

Unless I'm missing something really obvious, I think this means that anyone
who wants to could just pretend to be this app, and it would work, because the
client secret is packed in. This just really seems wrong, but the library will
indeed get angry (as will the token server) so for the remainder of the test
period we'll have to roll with it.

The third thing that I wanted to get done was moving the code out of the hacky
async thread and into its own thread, so that we can control it better. However
I wanted to get a handle on how (or if) we could inline the configuration data
first because that has a bearing on how the implementation should look.

Tomorrow's coding will be in attempting to clean up the code and get all of the
requests we want into their own threads, so that we can focus on gathering
the information that we need and caching it for quicker access.
