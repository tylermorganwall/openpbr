openpbr provides the header-only OpenPBR library for use by other R packages
through LinkingTo. The package is intentionally minimal and fully developed
for this purpose. The exported openpbr_version() function is included for
testing the bundled library and reporting its supported material model version.

## DESCRIPTION formatting

The title and description now single-quote 'OpenPBR'. The description credits
Adobe without using a possessive and cites the paper describing the model:
Andersson et al. (2025) <doi:10.1145/3744199.3744632>. C++ remains unquoted.

## Bundled code attribution

All 51 bundled headers match Adobe's OpenPBR implementation at revision
`c91aad1d1ce1693e803f039d7c92c2965c4eb013` byte for byte. The history of those
files identifies Peter Kutz, Julien Guertault (virtualzavie), and Yining Karl Li.
They are listed as contributors in Authors@R, along with Tizian Zeltner,
Brent Burley, and Matt Jen-Yuan Chiang, whose linearly transformed cosine sheen
implementation and lookup table are credited in the bundled headers.

Authors@R identifies Adobe as the copyright holder of the bundled
implementation and Tyler Morgan-Wall as the author, maintainer, and copyright
holder of the R packaging. The existing header notices are unchanged.
The installed COPYRIGHTS file records the upstream sources, and the package
includes a copy of the Apache License, Version 2.0.
