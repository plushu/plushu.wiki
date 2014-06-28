## The bash boilerplate

The following 2 lines open every executable script in plushu:

```bash
#!/usr/bin/env bash
set -eo pipefail
```

The following is the rationale for each.

### Line 1 (shebang)

    #!/usr/bin/env bash

We use `/usr/bin/env` to get the path to `bash` because certain systems may be set up so that a newer-installed version of `bash` is placed higher in `$PATH` than `/usr/bin/bash`. This is common in Mac OS X environments, which often ship old (3.*) versions of bash in `/usr/bin`, and users install a more recent one in their homes, which they want to use to test a script's correctness. 

### Line 2 (options)

    set -eo pipefail

We `set -e` so that any uncaught error in the script will cause it to exit, and we `set -o pipefail` so that an error in the middle of a pipeline will read as a failure as well (normally, the success or failure of a pipeline is decided by the last command in it).