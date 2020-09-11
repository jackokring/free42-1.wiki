Current State
=============

Maybe do some more edits if I work out a build and how to get some commands to appear in menus after finding out how to allocate opcodes.

* */common/core_commands5.cc* - Does not evaluate `Σx^2*y` so adding it in `R24` (or an extra statistics register counted from the base if the location changed) seems good to me. Allows weighted SD sample version (n - 1). This seems logical as any HP-41 compatibility required can expand and move the statistics registers or just work in linear compatibility mode as it only affects all sigma mode. Weighted standard deviation is my first new command `WSD` (working out how to add them). - *Rationale:* `R24` is just an element of an expandable `REGS` matrix. Relocating the statistics base by `ΣREG` (maybe expanding the register array), moving `REGS` to a temporary variable or altering code to use another register instead of `R24` are all valid solutions if needed. Involved edits to `PRΣ`, `CLΣ` and the command menu tables.

* */common/core_commands5.cc* - Does not do quadratic regression. Add in 7 more statistics registers and use flags 19 (on) collect data and 20 (fit) quadratic fit. Adds commands `QΣ` (to enable data collection) and `QF` (to enable quadratic fit). - *Rationale:* Useful when you need it. The `REGS` may be expanded or statistics may be relocated via `ΣREG`. The default size of `REGS` now 32. `SLOPE` returns a complex number if q quadratic fit is done, and the squared term is the imaginary and linear term is real.

* */common/core_commands5.cc* - Makes operator calculation difficult by not having access to a functional argument. Adds command `GEN` which uses a previous `PGMINT` command to obtain a function name to iterate over. Any function in its turn may use `GEN` (to become an operator) and call the marked for integration function. - *Rationale:* Saves on horrid indirect addressing and as many operators are related to calculus the `PGMINT` command was seconded (retaining all previous functionality too). Added `SRCL` to recall the stack from just before the last `GEN`. Added `SSTO` for completeness.

* */common/core_commands5.cc* - Adds commands `+R` to add X and Y and return the sum in Y and the residual of X not added remains in X and `WCSD` for standard deviation correction. - *Rationale:* Useful for precision accumulation, and getting your stats right.

* */common/core_commands5.cc* - Adds commands `SRCL`, `SSTO`, `MSTO`, `MRCL` and `ATOM` for operator and menu variable abstarctions. - *Rationale:* Useful for program abstraction.

* */common/core_commands2.cc* - Adds commands `QPI` for a rational display mode, `CFR` for continued fractions and `LTR` for continuations and yielding. Also `CFA` for asymptotics.  - *Rationale:* Useful to have and `LTR` might be easy logic complexity by placing decision state into a future code execution choice.

And more stuff!

Future Ideas
============

* *LIB F* - Using a7f0 to a7ff
* *Algorithm Improvements or Options*
* *Purifying Code and Variable Model*
* *IoT*

[Idea Webpage](https://kring.co.uk/2020/08/free42-android-app-longer-term/)

Jacko