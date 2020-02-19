# Home
Notes in addition to what's on
[the project web site](https://saugns.github.io).

## Versions
v0.3.0 is the first version named saugns. The v0.3.x versions are based on the 2012 "sgensys" code
(with extensive changes rebased down into newer, untagged sgensys v0.2.x versions).
The v0.3.x tags can be used to reach down to snapshots for the obsolete 2012 versions released at Gna!.

Future versions after v0.3.x rework the code from a simpler 2011 "mgensys" starting point
(re-using various smaller modules and debugged parts from the v0.3.x history).

## Scripts
The scripts in examples/ show how various things can be done.
Some in devtests/ also do, but others have different purposes,
e.g. parser tests, or sketching out ideas for further development.

## Planning
Several main tracks of further development have been planned
since the project was resumed in late 2017.
* Clean-up: Refactoring, bugfixing, basic quality improvements, minor tweaks. Initial clean-up done as of v0.3.0. Crudely anti-aliased square and sawtooth wave types done as of v0.3.3.
* Further features: Supporting noise generation. A syntax for ADSR envelopes (instead of having to use several value ramps in succession). Abstractions for sound re-use in script after definitions.
* New language: The current parser and generator design has limitations seen when considering adding further features. (The simplicity wouldn't scale.) A major redesign has sketchily been considered since 2012. Ideas gathered during the 2017-2019 clean-up can make for bridging the gap.
* Interpreter and renderer: An idea that will likely fit both into intermediate and longer-term redesigning is to replace the current generator with an interpreter running a simple byte-code language, and rework the generator into a renderer for output in a simple format. (The current "program" handled by the generator is suitably simple, but different from what would be needed.) Complexity (handling of semantics) in the parser must be shifted out into later phases of handling the input if further features are to be added.
