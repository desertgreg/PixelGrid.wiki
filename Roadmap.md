# Menu System
* Apps to use an 11x11 rgb icon rather than 8x8 1bit 
* Implement built-in stopwatch app
* Implement built-in paint app 

# Graphics Engine
* Implement state system for blend mode
* How should we handle brightness?
  * Images expected in 0-255 pixels but scaled down during drawing?
  * Images expected to be pre-downscaled? (existing images are this way)
  * Allow over-brightening? (e.g. a bunch of additive particles can add up)
* Fonts? (probably not)
* 3 pixel wide Number font

# Sound Engine
* 2 or 4 sound channels (mixing)
* Support 8kHz, 16kHz?  Probably not, 4kHz good enough.
* Volume control when you play a sound
* Looping sounds (music loop)
* Fade in/fade out per sound channel (so you can stop music)
