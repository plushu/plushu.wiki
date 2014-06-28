## The bash boilerplate

The following 2 lines open every executable script in plushu:

```bash
#!/usr/bin/env bash
set -eo pipefail
```

The following is the rationale for each.

### Line 1 (shebang)

    #!/usr/bin/env bash

We use `/usr/bin/env` to get the path to `bash` because certain systems may be set up so that a newer-installed version of `bash` is placed higher in `$PATH` than `/usr/bin/bash`. This is common in Mac OS X environments, which historically ship with an old (3.*) version of bash in `/usr/bin`, where developers often install a more recent one in their home directory (via `brew` or `macports`) to use when test a script's correctness. 

### Line 2 (options)

    set -eo pipefail

We `set -e` so that any uncaught error in the script will cause it to exit, and we `set -o pipefail` so that an error in the middle of a pipeline will read as a failure as well (normally, the success or failure of a pipeline is decided by the last command in it).

Without exiting on uncaught errors, a script may continue execution after an unforeseen problem has arisen, further compounding whatever issue may have caused it to fail.

Using `set -e` as a standard practice is not universally agreed upon, but [when used properly](http://fvue.nl/wiki/Bash:_Error_handling), it comes out better than the alternative.