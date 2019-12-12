# Devember 2019 - Day 5


## Project - Sudoku


Apologies for the lateness on this Devlog, but on this day I stayed up well past
midnight (and spent more than an hour) working on code changes to the game and
followed it up with a busy day at work.

The largest of the changes here are all down to the rendering code. Now that we
have the basic structure down on how the underlying code should be arranged
and how we're going to work things, it was time to finalize the visual layout.

The non-square nature of the boxes was an issue because it gets in the way of
nicely centering an answer into the box, as well as complicating how hints will
be displayed.

To solve the problem I took to the Internet and found a square font (un-
ironically named `Square`) that fit the bill perfectly. It's by Wouter van
Oortmerssen and is licensed `CC BY 3.0`; you can snag it from
<http://strlen.com/square/> if you're interested.

The settings for our custom syntax now include a setting to enforce this font
face. An unfortunate side effect of this is that we can now no longer use the
box-drawing characters to draw the grid as planned, since this font does not
have glyphs for them. Sublime's fallback font mechanism can still find and
render them, but they're not the same size.

Now for those unfamiliar, in Sublime items can only be syntax highlighted by
`scope`, `scope` is applied by a syntax definition, and a syntax definition is
just a list of regular expressions.

This gets in the way of us being able to display things nicely because we need
a way to represent different aspects of the game in a way that is unambiguous
but also not ugly.

What we actually have (animated gif below) is the clever trickery of having the
syntax apply known scopes to things that we want to hide along with a color
scheme update that adds color rules that make the hidden things be the same
color as the background.

The result of this is that we can represent a correct answer with something
like `+5+` and an incorrect answer with `x5x`, then apply scopes to the digit
portions so that we can color them correctly and also apply a custom scope and
color rule to the `+` and `x` characters so that they appear to be invisible.

The same trick is also done with the characters on the edges of the grid boxes,
which makes the whole thing look a little nicer. A downside to this is that you
can see them on the corners of the currently selected cell due to the way that
regions apply their colors. It may be possible to mask this with a custom color
rule but I ran out of time to play with that, so more on that upcoming most
likely.

The last thing to say is that the game now tracks the state of the puzzle that
it is presenting. Each grid cell as an associated answer (0 means empty), a
state that indicates if it is right or wrong (for rendering) and a list of the
assigned hints.

The controls are now more complete as well. Using the spacebar toggles between
entering a hint and entering an answer, and pressing a number key either
toggles the state of the hint for that number or enters the answer.

Still missing is validation code, so for testing purposes the input handler
treats shifted versions of the numbers as incorrect answers, so that we can
verify that things work as expected.


![New Game Board](https://raw.githubusercontent.com/wiki/OdatNurd/devember-2019/images/day5.gif)
