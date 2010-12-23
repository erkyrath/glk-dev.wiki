Planned Glk spec updates:

## First update

(These are simple updates which don't require a whole lot of design work.)

* glk.h header should use 32-bit typedefs for glui32 and glsi32. (Include stdint.h.)

## Future plans

* Multi-interface changes for glk.h. This would require changing every API call to take a context pointer, with #defines for backwards compatibility to existing code. (Both app code and library code require backwards compatibility! Headache.)

* Network API

* HTML windows. (Must work both in Quixe and in native apps that use WebKit or other HTML widgets.) (In Quixe, this should also have some connection to the outer document frame.)

