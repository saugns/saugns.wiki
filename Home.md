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
The program was originally developed in 2011-2012. Meant to
have a "retro"-touch from the start, it was originally inspired
by the "sound" of the 16-bit video game era, particularly
Sega Genesis games and the FM synth side of the samples vs. FM divide.

The design unfolded bottom-up, experimentally, into something very
compact and simple - which also applies to the scripting language.
But it became clear that much, much work would be needed to make it
truly suitable for writing music in, as opposed to merely experimenting
with sounds. Far greater expressiveness was hoped for than was
straightforward to arrive at.

Various sketchy ideas for further development remain from this period.

The program was first called "mgensys" and then renamed "sgensys".
Two sgensys versions were released in 2012 at Gna!, with OSS
system audio support and WAV file output support. Historical
versions are available in the modern git repository.

### 2013-2014
The project stagnated after a time of mostly theoretical focus.
In 2013, Linux ALSA support was added, and some quick
experimentations with redesigns in mind remain from that year
and 2014.

Two 2014 snapshots in the version history capture the
sketchy outline of a lexer (meant to go along with a new language with an undecided syntax),
and before that, incomplete ideas for a more intermediate redesign of the old system.

### 2017-2019
The project was revived in Nov. 2017, with a mix of clean-up work and some experimentation.
A year later, the code was cleaner and more portable, but features largely the same.
By May 2019, a basic intermediate redesign was done.

The main changes are in the scanning and parsing, but the language
mostly remains the same. New low-level code has been spun
off from the 2014 test lexer, making it easy to extend command-line
options.

Also notable is better audio mixing, 3 added wave types,
and automatic downscaling of amplitude by the number of voices
(easily added as voices were already counted).

The result is a compromise between the old design and experiments,
with a view to further changes.

In Jan. 2019, the project and program was renamed to saugns
and the language to SAU (Scriptable AUdio).