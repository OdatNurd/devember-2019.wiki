# Devember 2019 - Day 3


## Project - Sudoku


While doing some other things today I kept thinking back on the issues I was
having yesterday with coming up with a syntax definition for the display of the
grid that would make finding the appropriate place to insert text for the
content of cells easy.

To expand on that issue a little bit, there is a `view.find_by_selector()`
method that will easily locate all of the places in a `view` where a particular
selector can be found, which is ideal for our purposes of being able to locate
the cells quickly and easily.

This falls down a bit if the syntax can be ambiguous because syntax
highlighting in Sublime is done a line at a time in a forward direction. This
means that a line later in the file can be influenced by how a line earlier in
the file was interpreted, but not the other way around. The display of the grid
uses the same text as the first line of a group of three and the last line;
hence by the time the syntax is in a position to realize that the bottom line
is a bottom, it's too late to do anything about it.

An upcoming build of Sublime is going to include some changes to how syntax
definitions work to allow them to be non-deterministic, which would solve this
problem, but we're not there just yet. For our case here we could also brute
force the syntax a bit, but that seems sort of kludge-y.

Since the ultimate plan is to use box drawing characters and those would most
definitely be unique for the corners, while waiting for the Sublime bug
regarding crashing when inserting them to be fixed I opted instead to make the
display non-ambiguous by changing the characters used for the corners and edge
intersections.

WIth that change out of the way I worked a bit on the rendering system. Now in
Sublime only a `TextCommand` can modify the content of a buffer because only a
`TextCommand` is given an `Edit` object when it's executed, which is needed for
all API functions that modify the buffer.

So for our rendering I pondered a bit and decided that we'd have a single
command that does all of the rendering, based on an argument that you give it
to tell it what to render. The code in the command defers to a method in the
class with the same name as the action to do the actual rendering.

I bodged together some quick proof-of-concept code on rendering the actual
puzzle content itself, which includes pre-grabbing the locations of all of the
cells on the first render call and then using those positions to fill out the
cells. This needs to be cleaned up somewhat and made better, but at least now I
know that I can do what I want in the way that I had envisioned it, and it
seems like it's going to work out OK.

With a few more rendering commands under our belt, we should be most of the way
there for a functional game prototype.

![Sample Grid](https://raw.githubusercontent.com/wiki/OdatNurd/devember-2019/images/day3.png)