# Home
Notes in addition to what's on
[the project web site](https://saugns.github.io).

These notes can be found both on GitHub and on Codeberg.

## Versions
The source releases use plain git tags, and the release notes are stored in the `v*` tag messages, each viewable with `git show v*`. To see the full difference between tagged versions, use `git diff vOLD vNEW`. (This works no matter how extensive rebasing has been done.)

Unfortunately, the web UIs of GitHub, Codeberg (Gitea), and Framagit (GitLab) don't offer nearly as good diffing as the command-line `git` tool. But for the tag messages, the GitLab UI [at the Framagit mirror](https://framagit.org/sau/saugns/-/tags) straightforwardly lets you have a clean look at the messages (click a tag name to get a properly formatted display).

Changes have ended up curiously layered: the released v0.3.x saugns versions have a history in which changes often move down to the evolving untagged v0.2.x sgensys versions (on top of the older 2012 snapshots once released at Gna!). This may be because the old vision for "sgensys" as a simple program can still be worked towards until complexity grows and code is reorganized differently. The features and the "SAU" language are still developed quite incrementally.

### Old plan
Future versions after v0.3.x rework the code
from a simpler 2011 "mgensys" starting point
(re-using various smaller modules and debugged parts from the v0.3.x history).

## Scripts
The scripts in examples/ show how various things can be done.
Some in devtests/ also do, but others have different purposes,
e.g. parser tests, or sketching out ideas for further development.

### Dealing with upgrades
For new versions, syntax changes that require adjusting one's own scripts
are mentioned in the tag messages. For example, if a wave type is renamed,
then some searching and replacing may be needed.

The [Syntax changes](Syntax-changes.md) page has a shorter version which
may be updated ahead of new versions being tagged.

## Planning
Several main tracks of further development have been planned
since the project was resumed in late 2017. This is sketchy and a bit dated.
* Clean-up: Bugfixes, basic design improvements,
  and simple audio quality improvemets, done in v0.3.x.
* Further features: Supporting noise generation.
  A syntax for ADSR envelopes
  (instead of having to use several value ramps in succession).
  Abstractions for sound re-use in script after definitions.
  Other envelope ideas are also welcome, as ADSR doesn't cover everything.
* New language: The current parser and generator design
  is too limited for adding various features, and if more
  are to be added cleanly, complexity (handling of semantics)
  should be shifted into later phases of handling the input.
  A major redesign has sketchily been considered since 2012.
  Ideas gathered during the 2017-2019 clean-up can help bridge the gap.
* Interpreter and renderer: Replacing the current generator
  with an interpreter running e.g. a simple byte-code language,
  using modular generation of smaller types of audio blocks.
