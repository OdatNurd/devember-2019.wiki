# Devember 2019 - Day 1


## Project - Sudoku


Development on this first day of Devember was kept to just a little bit over an
hour because I had to finalize some edits and upload the video for the YouTube
channel that was due out the next day. As a result, the first day of
development time was spent on setting up how our game will display and trying
out some things to customize the interface a little bit.

What we have so far is a custom syntax (with no rules as of yet) to apply to
the `view` that will house our game, so that we can use some syntax specific
settings to control the display a little bit. This includes turning off the
gutter and setting the view to draw centered, which seems like a good way for
something like this to be displayed since it will make Sublime do all of the
hard work of centering the grid on the screen.

There is also a command for starting a new game, which creates a brand new
window and populates it with a single view. This isn't strictly necessary, but
my thought was that as a game it should be divorced as much as possible from the
usual interface of Sublime.

To that end the custom window has all of the window chrome turned off (menu,
tabs, status bar). There are also some event listeners that block some commands
and custom key bindings to block other functionality as well. What this leaves
us with is a window with no context menu and for which you can't open the
command palette or the usual navigation panels like `Goto Anything`.

On the whole I think this is a nice way to go for this, although all things
told I have confused myself more than once with not being able to open the
command palette while the game as the focus, so there's a distinct possibility
that I  will need to implement a `devmode` setting of some such to temporarily
turn that off to make debugging easier.

The original plan for day 1 was to include also setting up a visual for what
the board might look like, but while doing that I ran into a bug in Sublime
that slowed me down. The upshot of this is that Jon is now aware of the bug and
it  will be fixed in the next build, but it did stop me from getting as far as
I would  have liked.
