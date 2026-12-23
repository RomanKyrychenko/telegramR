# CRAN Submission Comments — telegramR 0.0.3

This is a minor release: bug fixes, faster decoding and a fix for the
"forceSymbols" NOTE on r-devel-linux-x86_64-fedora-clang.

## Test environments

* Local: Ubuntu 24.04, R 4.3.3, `R CMD check --as-cran`
* GitHub Actions: Ubuntu 24.04 (R-devel, R-release, R-oldrel-1),
  macOS (R-release), Windows (R-release)

## R CMD check results

0 errors | 0 warnings | 1 note

* Installed size (~17.7Mb; `R` 13.0Mb). `R/types.R` is generated from
  Telegram's TL (Type Language) schema and contains the full set of protocol
  classes; complete MTProto coverage needs it. The source tarball is ~3.4Mb.

The local run also reported notes that come from its sandboxed network (URLs
could not be reached, "unable to verify current time") and from the local R
build (a non-portable `-mno-omit-leaf-frame-pointer` flag in Ubuntu's R
configuration, not in the package). These do not apply on CRAN.

## CRAN check results for 0.0.2

All flavours are OK except one NOTE on r-devel-linux-x86_64-fedora-clang:
"Please ensure forceSymbols = TRUE in dynlib 'telegramR'". This version
registers its native routines with `R_forceSymbols(dll, TRUE)`; all `.Call()`
sites already pass registered symbols.

## Reverse dependencies

There are no reverse dependencies.

## Changes in this version

* Native routines are registered with `R_forceSymbols(dll, TRUE)`.
* Faster decoding of Telegram responses, including a compiled table-driven
  decoder for message pages.
* Username lookups are cached per client, which avoids Telegram's rate limits
  (FLOOD_WAIT); rate-limited lookups are reported as such.
* Fixed a leaked file connection in uploads, truncated video downloads, and
  zero reactions reported by `download_channel_reactions()`.
* Decoding problems now raise a classed warning instead of failing silently.
* Console output uses 'cli'; the 'logger' dependency is dropped.
* `inst/CITATION` now cites a single URL.
* 'tibble' (already in Imports) is now imported in NAMESPACE, so returned
  tibbles always print compactly, including in the vignettes.
