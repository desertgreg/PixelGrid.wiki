# Menu System
* (DONE) Apps to use an 11x11 rgb icon rather than 8x8 1bit 
* Implement built-in stopwatch app
* Implement built-in paint app 

# Graphics Engine
* (DONE) Implement state system for blend mode
* (DONE) How should we handle brightness?
  * Want to be able to create images at normal brightness so we will dim during drawing
  * Allow over-brightening? (e.g. a bunch of additive particles can add up)
* 3 pixel wide Number font (hex)
* 16bit (4:4:4:4) color format images

# Sound Engine
* 2 (or 4?) sound channels (mixing)
* Support 8kHz, 16kHz?  Probably not, 4kHz seems good enough.
* Volume control when you play a sound
* Frequency control when playing a sound (speed up or down)
* Looping sounds (music loop)
* Fade in/fade out per sound channel (so you can stop music)
