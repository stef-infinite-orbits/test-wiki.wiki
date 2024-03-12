# Coding Rules

This applies to any flight code.

Flight SW code shall respect the following rules, in order to foster the following objectives:

- Correctness - insurance that the code correctly does what it is designed to do. This includes static correctness, and dynamic correctness (multi-threading).
- Debug ability - to allow better capacity to analyse problems.
- Maintainability - to allow capacity to update (correct or evolve) the code over the next years (typical life of a satellite is over 5 years) by other persons than the original author.
- Performance - to allow optimised execution in a constraint flight environment.


## Generic rules

**GEN-1: all function return value shall be analysed, or ignorance shall be explicitly commented.**

If a function returns a value, there is a reason for it.
Rationale: correctness.

**GEN-2: recursive functions are forbidden.**

This applies to directly recursive functions as well as cycling recursive functions (i.e. function A which calls function B which calls function C which calls function A is forbidden). Recursive functions make it impossible to dimension the stack size.
Rationale: Correctness, maintainability, performance.

**GEN-3: Use of explicit parenthesising shall prevail over C (or language) operators priority.**"

C (or language) operators priority can be unclear/mis-known.
Rationale: Correctness, maintainability.

**GEN-4: Any used type shall be of explicit length.**

For example, use of C char (8 bits) or short (16 bits) is allowed, but not use of int (can be 16, 32, 64 bits depending on the target architecture).
Rationale: correctness, maintain ability.

**GEN-5: Implicit casts are forbidden. Explicit casts shall be documented to demonstrate no precision loss/overflow can occur.**

Rationale: correctness, maintain ability.

**GEN-6: All variables shall be initialised before use, preferably at declaration.**

Rationale: correctness.

**GEN-7: all possible cases in a switch statement shall be mentioned, fallbacks are forbidden and default statement shall be documented and justified.**

Rationale: maintainability.

**GEN-8: magic numbers are forbidden (constant shall be declared instead).**

Rationale: maintainability.



## Code formatting rules

**FMT-1: limits in number of lines shall be as follows:**

- File <=1000 lines of code (e.g. not including comment only lines)
- Functions <=100 lines of code (e.g. not including comment only lines)

Rationale: Long functions are difficult to analyse (correctness) and maintain (maintainability).


**FMT-2: There shall be no more than one instruction per line.**

Rationale: Debug ability, maintainability.


## Memory management

**MEM-1: Dynamic allocation is forbidden.** 

All variables shall be either statically allocated, or allocated on the stack.
Rationale: this avoids memory fragmentation (correctness), memory leaks (correctness), and allows reproducibility (debug ability).


## Miscellaneous

**MISC-1: Commented code is forbidden in flight SW.**

Commented code shall be removed from the flight SW.
Rationale: maintainability, commented code doesn't bring any added value and might be confusing to why this code is commented.

**MISC-2: Debug traces are forbidden in flight SW.**

Debug traces shall be removed from the flight SW.
Rationale: maintainability, performance.

**MISC-3: Compiler specifics shall not be used.**

To allow change of compiler in the future.
Rationale: maintainability.


# Code Rules Verification

The code rules are verified by the following means:

- Run of code checking tool on every piece of code (e.g. cppcheck).
- Run of pretty printing tool <TBD> before final commit of the code.
- By human cross reading to ensure the content of the code is understandable and correct (with regard to its intention, described in the design), and detect rule violation that would not be detected by tools.


# MISRA Rules configuration

The used code rule checking tool will be configured to verify the following MISRA rules: <TBD>
