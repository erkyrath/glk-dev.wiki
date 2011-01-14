Planned Glk spec updates:

## First update (spec 0.7.1)

(These are simple updates which don't require a whole lot of design work. See [[Glk 071 draft spec changes]]. I'll publish the spec when I have each change implemented in GlkTerm and Quixe.)

* *(DONE)* glk.h header should use 32-bit typedefs for glui32 and glsi32. (Include stdint.h.)

* *(specced)* A way to set line-input terminator keys (so the game can react to function keys, etc, during line input)

* *(specced)* A way to set whether line input is automatically echoed to the window, when input is completed or cancelled. (Currently it always is, but in certain cases you want to suppress that.)

* *(specced)* The always-popular "draw a border between these windows" flag.

* *(DONE)* Calls to decompose and renormalize a bufferful of Unicode text.

## The stylesheet update

## Future plans

* Multi-interface changes for glk.h. This would require changing every API call to take a context pointer, with #defines for backwards compatibility to existing code. (Both app code and library code require backwards compatibility! Headache.)

* Wall-clock API

* Network API

* HTML windows. (Must work both in Quixe and in native apps that use WebKit or other HTML widgets.) (In Quixe, this should also have some connection to the outer document frame.)

