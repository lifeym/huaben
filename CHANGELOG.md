# Revision history for huaben, stdlib, and tihua


## 0.1.1 (2026-12-11)

### Features

* stdlib (std/os): Add isFile and isDir functions.
* stdlib (std/string): Add padLeft, padRight, and repeat functions.
* Syntax: Add the logical NOT operator (!) for boolean negation.

### Bug Fixes

* Runtime (hb.str): Wrap strings inside container types with raw string delimiters during stringification.
* Parser: Fix unary minus (-) operator precedence where expressions like f -1 were misparsed as binary subtraction (f - 1), by checking for adjacent numeric literals and adjusting expression precedence.

## 0.1.0 (2026-12-08)

• Initial release.
