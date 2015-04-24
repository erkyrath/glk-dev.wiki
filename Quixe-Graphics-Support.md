The 2.1.0 release of Quixe adds support for image display (drawing images in text and graphics windows).

This leaves us with a problem. The game code specifies images by number; the image data must be pulled from another source. How does this work?

If Quixe loads the game from a Blorb file, the image data is also encoded in the Blorb, so the problem solves itself. However, Blorb extraction in Javascript is very slow! And it uses a lot of memory.

I7's "release along with an interpreter" feature is already Blorb-free, for just those reasons. It loads the game from a static file (wrapped in Javascript so that Quixe can understand it). We would like to extend this to load image data from static files as well.

