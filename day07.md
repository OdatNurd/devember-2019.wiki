# Devember 2019 - Day 7


## Project - Sudoku


This is, I think, the last day of work on this particular project, and we'll be
transitioning into something else tomorrow. The ultimate goal of this project
has now been reached, which was essentially to see how trying to create a text
based game in Sublime might be done. I think we've achieved that, and the world
has enough Sudoku games that I don't think we need to spend more time polishing
this one.

The work for tonight wasn't as much as I was hoping to get done due to some
time constraints and other obligations. However the main thing that I did want
to do was playing with applying custom region colors based on region rules in a
color scheme, and we've got that now.

What this change ultimately brings (and you can see it visualized below) is that
when the cursor is selecting a particular value, all of the other values (both
correct and incorrect) highlight to show you where they are.

This is achieved by using regions to select them, but having a color scheme
scope that applies a background color so that Sublime doesn't invert things like
it usually does.

Behind the scenes, Sublime tries to do you a favor when you apply a scope as a
region by doing background color conversions if the background of the area that
has the scope applied is the same as the background in the scope.

The general idea is that since you can render a region with no outline, if the
fill was to be the same color as the background things would be invisible, and
that would be bad.

In fact we want that to happen, but it turns out that Sublime uses some form of
strict equality for this comparison, so by adding a background color to the
scope that is ever so slightly different than the real background color, they
appear to be different to Sublime even though visually they're
indistinguishable.

With this set of changes, I think we're now done with this project (for Devember
at least). Feel free to fork the code and continuing working on this (or using
it as the basis for something else), I'd be interesting in seeing where you
take it!

![Answer Hilighting](https://raw.githubusercontent.com/wiki/OdatNurd/devember-2019/images/day7.gif)
