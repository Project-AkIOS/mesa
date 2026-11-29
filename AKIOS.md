# AkIOS's Mesa

Mesa as AkIOS's Metal driver uses it: the panfrost compiler (Mali-G715, Valhall) and our AIR front end
(`src/compiler/air`), built for iOS (arm64e) and for the build machine by the metal repository's
`tools/mesa/pan/mk-pan-ios.sh` and `mk-pan-host.sh`, from this checkout (`akios/mesa`).

- The first commit is the Mesa release the tree is based on, unchanged (26.2.6).
- Every change after it is a commit of its own: our fixes (`pan/bi: ...`, `compiler/air: ...`) and fixes
  taken from upstream Mesa `main`, applied with `git am` so that they keep their authors and messages.
- Moving to a newer Mesa release: rebase these commits onto it; drop the upstream ones it already has.

Mesa is MIT licensed (see `docs/license.rst`); so is the AIR front end (each file's header).
