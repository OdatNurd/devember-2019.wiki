# Devember 2019 - Day 4


## Project - Sudoku


The name of the game tonight was getting our rendering scheme all set up and
ready to go, in preparation for actually being able to play the game, and in
that regard I think we're good to go.

In giving the existing code more thought, I was rather happy with the scheme
for having a command that takes an `action` parameter and executes a method
with that name as a nice way to abstract away the translation between an
external key binding or plugin invoking us and finding the right code path.

While pondering how to go about making the edits that we need, it occured to me
that due to Sublime being a text editor, the way that it represents coordinates
is best suited for text manipulations not quite on the level of someone driving
a game.

So based on that one imagines that the code could get perhaps a little hairy,
and that could make things harder to follow. To that end I decided that there
should be two commands; one to drive the game with logic and one to do the
rendering of changes to the buffer.

Since both should use the same mechanism, I factored away the code that the
render class is using to a base class so that it could be utilized from two
different commands, which seems to work quite well.

This also changes the responsibility of things a bit, since the command that
will drive the game needs to hold the state entirely. We're envisioning that for
a game like Sudoku, everything will happen in response to key presses, so those
bindings can just invoke our command with an appropriate `action` argument.

What we have thus far is the ability to move the currently selected item around
the grid. With a little bit more code for handling key presses, we can implement
a working version of the game that allows you to enter notes and fill out
cells when you know the answer.

![Moving Selection](https://raw.githubusercontent.com/wiki/OdatNurd/devember-2019/images/day4.gif)
