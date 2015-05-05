#on pong

Is pong interesting? 

A recent Ludum Dare mini jam used pong as the theme, resulting in a large amount of innovative twists on the concept.  One entry in particular combined pac-man and pong, a gif of which currently has

### [14,692,601 views on Imgur](http://imgur.com/gallery/KIRCp4S)

Pong derivatives are interesting!

This workshop isn't about writing pong, but about **designing systems** to write things like pong. Things we can't imagine but suspect are somewhere in the infinite variations of pong, and may be easier to find with more expressive tools.

## critiquing our current systems

[I wrote pong.](pong)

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

# Back to thinking (and reading)

* we want a system with tiny vocab 
* (phonemes instead of words)
* we want a system that doesn't "do" anything, but provides a better lang for doing
* moving closer to a DSL (domain specific lang)
* these ideas are out there, look to established concepts first

# Start writing code for imagined systems

* not for evaluation, it's all in your head (think trying on outfits).
* is it clear? is it verbose and expressive?
* iterate the code as you realize implementation

## 2 imaginary systems

[component entity system](compentity) - inspired by Unity

[predicate dispatch system](rules) - inspired by Inform7

# now we vote on which one to implement!



