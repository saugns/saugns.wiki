Main syntax changes between versions
====================================

The first tagged version `v0.3.0` is compared to the historical `sgensys-20120401.tgz` version. Changes after it are also described in [the tag messages](https://framagit.org/sau/saugns/-/tags). The writing below is a shorter summary. This list may be updated ahead of new versions being tagged.

## v0.3.11

 * For modulation with value range, change delimiters
   between the values from `X,Y~[...]` to `X-Y[...]`.
 * Rename compound step `;`-separator to `,`. Add optional `;`-terminator for any step.
 * Ramp syntax:
   - Rename `c` before ramp name to `r`.
   - Rename ramp `cos` to `sin`.
 * Numerical expressions:
   - Add functions `cos(x)`, `rand()`, `seed(x)`, `sin(x)`, `time()`.
   - Add constant `pi`.

## v0.3.10

 * Timing syntax: (Also a big-issue fix for `;`.)
   - Rename forward-shift `\` to `/`. Remove special value with literal `t`.
   - Replace `s` silent time padding parameter with new, more flexible `\` subshift syntax.
   - Make `|` reset, not add, delay to add for next step to prior duration.
   - Remove special value for `t` parameter with literal `*`.
 * Add phase named constant 'G' for golden angle.

### v0.3.10b

 * Add new `p+f[...]` syntax, for frequency-linked PM.

## v0.3.9

 * Wave types:
   - Rename `sha` to `ahs`, `szh` to `hrs`, `ssr` to `srs`. Add `ssr`.
   - No longer use rounded `sqr`, `saw`. Use new oscillator with DPW-ish aliasing reduction.
 * Ramp types:
   - Rename `esd` to `xpe`, `lsd` to `lge`. Add `cos`.
 * Numerical expressions:
   - Add functions `abs(x)`, `exp(x)`, `log(x)`, `met(x)`, `sqrt(x)`.

## v0.3.8

 * Nesting syntax: Rename undocumented generic `[...]` to `<...>`, still only for testing and further development.

## v0.3.7

 * Replace panning `P` keyword with channel mixing parameter `c` and `S c` for default, with named constants `C`, `L`, `R`.

## v0.3.6

 * Nesting syntax: Add undocumented generic subscope `[...]` for testing and further development.

## v0.3.3

 * Wave types: Remove `shh`. Also use rounded `sqr`, `saw`.

## v0.3.2

 * Comment syntax: Replace `#` with `#!`, `Q` with `#Q`.

## v0.3.1

 * For AM and FM parameters. Expressions like `fX f!Y[...]` change to `fX,Y~[...]`.

## v0.3.0

 * Nesting syntax:
   - List of operators and steps for them:
     From inside `<...>`, change to `[...]`.
   - Compound value (e.g. what is later called ramp arguments):
     From inside `[...]`, change to `{...}`.
   - PM modulator list prefix:
     From `p!`, change to `p+`.
 * Label syntax:
   - Names can now only contain alphanumeric characters and `_`.
   - Referencing syntax `:name` changed to `@name`.
 * Numerical expressions:
   - Only allow arithmetic and number sign within parentheses. (This went along with big fixes and more changes.)
 * Amplitude handling:
   - Enable downscaling of output amplitude by voice count by default. Using `S a` disables it.
   - Allow `a` (amplitude) parameter for AM and FM modulators.
 * Disable multiplicative inverse for `r` (relative frequency).
 * Ramp types `exp` and `log` renamed to `esd` and `lsd`,
   respectively (making way for changed `exp` and `log`).
   Added `hold`.
 * Wave type `srs` renamed `ssr`. Added `sha`, `szh`, `shh`.
 * Comment syntax: Also recognize C-style `/*...*/` and C++-style `//` comments.