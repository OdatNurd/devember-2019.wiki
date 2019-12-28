# YouTuberizer

The third project for Devember 2019 is a little more ambitious, and aims to
implement a plugin  that can talk to YouTube to do searches and potentially
updates as well. This one may run over two weeks or may get short shrift
depending on how well things go.

The overall idea for this is to help make YouTube channel management tasks a
little easier by using Sublime, since I tend to have it open 24/7 anyway. So
I'd like to be able to at least pull down information on videos on my channel
(and others) as well as perhaps be able to update information as well.

This project was started on [Devember day 15](day15).

## Progress

  * [Day 15](day15): Do research into how the YouTube Data API works; there is
    no code for this day.

  * [Day 16](day16): Set up a project on the Google developer dashboard, get
    some libraries into Sublime, and generate a simple list of videos to the
    console.

  * [Day 17](day17): Clean up the code and get it to cache credentials so that
    it's less of a pain to use. It's now a command that you can execute at will.

  * [Day 18](day18): Do some more research into OAuth2 data flows to get things
    more clear.

  * [Day 19](day19): Include encryption on the stored credentials, and inline
    our configuration so we can run packaged.

  * [Day 20](day20): Start working on separating the networking aspect into its
    own thead.

  * [Day 21](day21): Finalized the design for how the network thread and the
    user facing code will interact with each other.

  * [Day 22](day22): No coding or work was done on this day.

  * [Day 23](day23): Work on fleshing out the new network abstraction code.

  * [Day 24](day24): Debugging why our network requests seem to be failing in a
    way that seems like it could never have worked (although demonstrably it
    did).

  * [Day 25](day25): Fix the bug with our network requests not working, and
    finalize the design and coding for our new network code.

  * [Day 26](day26): Clean up the network code and flesh out some functionality

  * [Day 27](day27): A small bit of code refactoring and a bunch of research