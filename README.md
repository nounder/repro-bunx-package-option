Note how both `bunx` calls run the same binary.

```sh
~/P/repro-bunx-package-option
$ bun add -D dprint dprint-cli
bun add v1.3.3 (274e01c7)

installed dprint@0.50.2 with binaries:
 - dprint
installed dprint-cli@0.3.1 with binaries:
 - dprint

3 packages installed [149.00ms]


~/P/repro-bunx-package-option
$ bunx --package dprint-cli dprint | head -2
dprint 0.50.2
Copyright 2019 by David Sherret


~/P/repro-bunx-package-option
$ bunx --package dprint dprint | head -2
dprint 0.50.2
Copyright 2019 by David Sherret
```
