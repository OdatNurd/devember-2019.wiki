# Devember 2019 - Day 2


## Project - Sudoku


The first thing that happened on this day was I got into using the project wiki
for containing the devlog and almost immediately regretted the decision to do
this in a GitHub wiki without checking that it has what one might consider basic
wiki functionality.

This seems like a bit of a bungle on the part of GitHub; pages can't be stored
in folders for organization purposes, linking to a page and adding the extension
serves the page instead of showing the markdown, and the clone operation doesn't
offer an SSH option and you have to craft it yourself. On the plus side, they
do support tables, so I guess there's that.

In the realms of code, again for today I spent only an hour working on the code
for the project since I have some other tasks that I need to complete this
evening.

While working earlier in the evening I discovered a bug in the code from the
previous day, which presumed that all windows always have an active `view` in
them (discovered because the plugin was throwing errors in the console while I
was doing other things). So the first thing done was to fix that particular
mistake.

From there I played with a few different grid designs until I found one that
looks not too shabby. I would much prefer to use unicode box drawing
characters, but for the moment there's a bug in the build of Sublime that I'm
using that has problems with them, so I've opted for standard ASCII characters
instead for now.

The remainder of the coding time was spent working up some syntax rules to
provide some semantic information to the plugin (as well as for styling later).
In particular I tried to find a nice way to capture the top left of cells in
the grid with a specific `meta` scope, but was unable to find a nice way to do
it which didn't also capture the bottom left corner of the last cells in each
section of the grid.

This particular problem will go away once we get to use line drawing characters
for the grid, since the physical characters will be different on the corners
instead of being the same `+` character as they currently are.

The plan for tomorrow is to work on the interactivity and styling to visually
highlight the selected row and column with the arrow keys and allow moving that
selection around. This is going to include having to automatically generate a
color scheme to use based on the user's existing color scheme so that we can
highlight some extra scopes, which is something I've only played with a bit in
the past.
