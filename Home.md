# Home

Notes in addition to what's on [the main web page](https://saugns.github.io)...

## Versions
The commits setting a version number, from v0.4.0 and on,
are the new stable releases since the project was resumed in 2017.

## Documentation
The main documentation for the saugns program is the README file,
which contains a description of the scripting language.

The scripts in examples/ and devtests/ also show how various things can be done. 

## Planning
Several main tracks of further development have been planned
since the project was resumed in late 2017.
* Clean-up: Significant work has been done to refactor and restructure the program, without really changing the core of how it works. As of v0.6.1, this phase is largely done. New work in this area is tied into further redesign. The parser and generator are still very compactly written and require major reworking (preferably without undue bloat) if the limitations of the old design are to be moved past.
* Further features: Some basic things, like a proper syntax for ADSR envelopes (instead of having to use several value slopes in succession), are still missing. This, and other basic-enough additions, could be worked into the design either earlier or later among other possible changes.
* New language: The current language, and parser and generator design, has limitations seen when considering the impact of adding further features. (The simplicity at the core of how it works doesn't scale. Something new, but preferably still simple, is needed.) A new language and major redesign has sketchily been considered since 2012. The 2017-2018 clean-up has resulted in ideas for intermediate redesigning. The main difficulty is in tracking the implications of how things work in relation to a full-featured future program.
* Interpreter and renderer: An idea that will likely fit both into intermediate and longer-term redesigning is to replace the current generator with an interpreter running a simple byte-code language, and rework the generator into a renderer for output in a simple format. (The current "program" handled by the generator is suitably simple, but different from what would be needed.) The complexity (handling of semantics) in the parser is to be shifted out into later phases of handling the input.

## History
### 2011-2012
The program was originally developed in 2011-2012. Intended
to be both lightweight and useful for writing music, it was
originally inspired by the "sound" of the 16-bit video game
era, particularly Sega Genesis games and the FM synth side
of the samples vs. FM divide.

It was first called "mgensys" and then renamed "sgensys".
Two sgensys versions were released in 2012 at Gna!, with OSS
system audio support and WAV file output support. Historical
versions are available in the modern git repository.

Various sketchy ideas for further development and
future redesign remain from this period. 

### 2013-2014
Addition of Linux ALSA support (2013), and some quick
experimentation with redesigns in mind.

### 2017-2019
Extensive clean-up from Nov. 2017 to Feb. 2019,
improving portability, fixing bugs, improving output quality,
and restructuring code. Some minor changes and additions to
the script language, including adding a few more wavetypes.

The result is a compromise between the old design and experiments,
with a view to further changes.

In Jan. 2019, project renamed to saugns and the language to SAU.