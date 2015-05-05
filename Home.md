outline for my [clojurescript NYC workshop](http://www.meetup.com/ClojureScript-NYC/events/222110120/)

#on pong

Is pong interesting? 

A recent Ludum Dare mini jam used pong as the theme, resulting in a large amount of innovative twists on the concept.  One entry in particular combined pac-man and pong, a gif of which currently has

### [14,692,601 views on Imgur](http://imgur.com/gallery/KIRCp4S)

Pong derivatives are interesting!

This workshop isn't about writing pong, but about **designing systems** to write things like pong. Things we can't imagine but suspect are somewhere in the infinite variations of pong, and may be easier to find with more expressive tools.

## critiquing our current systems

[I wrote pong.](pong-implementation)

Then I spent a few days thinking about how else I could of wrote pong.


* delete utility code and mention personal utility curation
* (**this is a library!**)
  * we know libs, clojure libs are great

* eliminate boilerplate into an abstraction
* **this is an engine!**
* engines run under the hood
* engines have APIs, lots of specific terms for specific places in specific structure
* novel features need to be integrated externally, back to square one
* still a good thing, but it's not what we're looking for

With libs and an engine we can have better tools to make pong-likes.  Now we can explore, finding things like vertical pong, gravity pong, pong with 100 balls, pong with the paddles in the middle.

Are there concepts to explore outside this domain?  On monday the [#A11y game jam](http://jams.gamejolt.io/a11yjam2015) is starting, where you take a game and make it more accessible for players with disability.  Suddenly we are thinking about pong for the visually impaired.  Can we use stereo sound, volume, and doppler pitch to render the pong state?  Can we generate descriptive paragraphs for screen readers while maintaining the fast paced pong action?

Our libs and engine are now of little use.

# Back to thinking (and reading)

* we want tiny vocab instead of large API
* (phonemes instead of words)
* we want a system that doesn't "do" anything, but provides a better lang for doing
* moving closer to a DSL (domain specific lang)
* these ideas are out there, look to established concepts first

# Start writing code for imagined systems

* not for evaluation, it's all in your head (think trying on outfits).
* is it clear? is it verbose and expressive?
* is it fun? 
* clojure macros open a world of creative forms
  * be clear when leaving valid syntax forms (code walking macros add complexity)
* iterate the code as you realize implementation specifics

## 2 imaginary systems

[component entity system](compentity) - inspired by Unity

[predicate dispatch system](predicate-dispatch) - inspired by Inform7

# now we vote on which one to implement!



