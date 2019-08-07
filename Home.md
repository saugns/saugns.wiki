# Home
Notes in addition to what's on
[the project web site](https://saugns.github.io).

## Versions
v0.3.0 is the first version named saugns,
marking the end of the long-running clean-up begun in Nov. 2017.
(The repository also contains older versions named "sgensys"
and historical snapshot branches.)

Beginning with v0.3.0, tagged versions in use are final. Re-releases
after further changes will add an increasing letter after the version number.

## Documentation
There's pages about [command-line usage](https://saugns.github.io/usage.html)
and the [SAU language syntax](https://saugns.github.io/syntax.html)
on the project web site.

Further documentation, including a detailed, concise language reference,
is in the README file.

The scripts in examples/ also show how various things can be done.
(Some in devtests/ also do, but others have different purposes,
e.g. parser tests, or sketching out ideas for further development.)

## Planning
Several main tracks of further development have been planned
since the project was resumed in late 2017.
* Clean-up: Refactoring, bugfixing, basic quality improvements, minor tweaks. Initial clean-up done as of v0.3.0. Better-quality audio for square, saw, etc., wave types remain.
* Further features: Supporting noise generation. A syntax for ADSR envelopes (instead of having to use several value ramps in succession). Abstractions for sound re-use in script after definitions.
* New language: The current parser and generator design has limitations seen when considering adding further features. (The simplicity wouldn't scale.) A major redesign has sketchily been considered since 2012. Ideas gathered during the 2017-2019 clean-up can make for bridging the gap.
* Interpreter and renderer: An idea that will likely fit both into intermediate and longer-term redesigning is to replace the current generator with an interpreter running a simple byte-code language, and rework the generator into a renderer for output in a simple format. (The current "program" handled by the generator is suitably simple, but different from what would be needed.) Complexity (handling of semantics) in the parser must be shifted out into later phases of handling the input if further features are to be added.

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
In Jan. 2019, the project and program was renamed to saugns
and the language to SAU (Scriptable AUdio).

**v0.3.0**, released in July 2019, completes the basic clean-up work.
The biggest single design change is in the scanning and parsing, new
low-level code having been spun off from the 2014 test lexer.
Command-line options are expanded and strings can be evaluated with "-e".
Various syntax details have been tweaked (without changing basic capabilities).

Other notable improvements include better audio mixing,
3 added wave types, changes and additions to value ramp curves,
and automatic downscaling of amplitude by the number of voices
(easily added as voices were already counted).

**v0.3.x** versions after the first continue to tweak and refine
the syntax and program, without greatly changing audio generation
capabilities. (New major audio features are planned to go in v0.4.x,
and later, though preparatory and other redesign work may enter earlier.)
