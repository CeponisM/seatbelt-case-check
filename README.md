# seatbelt-case-check

A minimal check that macOS Seatbelt `file-write*` deny rules are matched
case-sensitively while the default APFS volume is case-insensitive. The
workflow fetches `anthropics/sandbox-runtime` at a fixed commit, builds it,
and runs its sandbox CLI against an exact-case and an alternate-case spelling
of a protected path. See `.github/workflows/repro.yml` and `repro.sh`.
