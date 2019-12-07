# Devember 2019 - Day 6


## Project - Sudoku


For all of an hour and a bit of work, what we have here is a single commit in
the repository. This is actually a bit of a cheat because this single commit
evolved over a period of an hour or so as I cleaned up the implementation a
little bit.

So what does this commit actually do? It performs a check on the state of the
board every time a user makes a move (including removing a guess) to see what
cells are valid or invalid, and then re-renders the state of things as
appropriate.

This is one of those semi-tricky things where I knew what it was that I wanted
to do and wrote code to do it, then once I knew that my technique worked, I
slowly refined it down, cleaning up and rewriting bits to make them smaller and
cleaner, checking along the way to make sure things still work.

This is a philosophy that I call _"Make it work, **then** make it pretty"_. The
general idea is to make sure that you actually know how to do a thing before
you start being all clever about it. Or if you will, it doesn't matter how
clever and succinct your code is if it doesn't do what it's supposed to.

So here I came up with some ugly code to make sure that what I was doing was
logically sound, then refined it. When I do things like this I tend to do it by
amending a previous commit (after testing shows the results are the same)
because I don't want to clutter up my repository with a useless history. This
also makes sure that if things go pear shaped you can get back to something
that you know worked.

The final version in the single commit could actually be rolled up even more,
but I'm going to leave it as it stands because it's more readable this way,
and for Devember that seems like a net win.

The algorithm that we're using here is basically:

  1. For each row, create a list of values that appear more than once
  2. For each column, create a list of values that appear more than once
  3. For each 3x3 grid, create a list of values that appear more than once
  4. Iterate over every cell, and if the value there appears in any of the
     three lists (as determined by the cell's row, column or grid), then that
     value must be invalid, so flag it as appropriate.

It's important to consider all of the possibilities for this; a naive approach
might be to find broken values in rows, then broken values in column, etc. The
problem with this is that a value may be broken for a row but not for a column.
So in order to do this you would need to start with no state at all (e.g.
`None`) and then set to `True` and `False` as appropriate, making sure to
clobber `True` with `False` if you find that it's invalid in one axis, but not
clobber `False` with `True`; doable but more work.

At this point, except for the fact that the puzzle is always the same this is
more or less playable. We're going to spend another couple of days on this
adding some polish to it. Things that I'd like to add (if we have time) are:

  * Lock the initial values of the puzzle so that the user can't modify them
  * Provide a subtle visual highlight on the other cells with the same value as
    the current cell, to make it easier to visualize
  * Include some simple key instructions
  * Generate live puzzles
  * A hint functionality (requires a puzzle solver if we don't generate our own
    puzzles)
  * Automatically remove hints on appropriate cells when you make a guess (this
    one is tricky since it also requires the ability to undo)

I'm not sure how many of these we'll be able to get done in the time alotted,
but I'm already pretty happy with the results of this proof of concept, so I'm
OK with that.