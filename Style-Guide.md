## The bash boilerplate

The following 2 lines begin every Bash script in Plushu and its plugins:

```bash
#!/usr/bin/env bash
set -eo pipefail; [[ $PLUSHU_TRACE ]] && set -x
```

The following is the rationale for each part of this.

### Line 1 (shebang)

    #!/usr/bin/env bash

We use `/usr/bin/env` to get the path to `bash` because certain systems may be set up so that a newer-installed version of `bash` is placed higher in `$PATH` than `/usr/bin/bash`. This is common in Mac OS X environments, which historically ship with an old (3.*) version of bash in `/usr/bin`, where developers often install a more recent one in their home directory (via `brew` or `macports`) to use when testing a script's correctness. 

### Line 2 (options)

    set -eo pipefail

We `set -e` so that any uncaught error in the script will cause it to exit, and we `set -o pipefail` so that an error in the middle of a pipeline will read as a failure as well (normally, the success or failure of a pipeline is decided by the last command in it).

Without exiting on uncaught errors, a script may continue execution after an unforeseen problem has arisen, further compounding whatever issue may have caused it to fail.

Using `set -e` as a standard practice is not universally agreed upon, but [when used properly](http://fvue.nl/wiki/Bash:_Error_handling), it comes out better than the alternative.

### Line 2, continued (tracing)

    [[ $PLUSHU_TRACE ]] && set -x

This line sets the script to output a trace of every command executed, for debugging. This allows a user to set "export PLUSHU_TRACE=true" in `.plushurc` to turn debug mode on for every action taken when running a command in Plushu.

(The `plushu` script itself places the second part of line 2 farther down in the script's execution, after the `.plushurc` that would set it has been sourced.)

## Other Bash conventions

### Quoting

Except for assignment, variables in Plushu are *always* quoted unless whitespace splitting or globbing is *explicitly needed*.

Even if a variable will never have a value with whitespace or glob characters, it is still quoted, for consistency. Also, you never know when some outside factor will break your assumptions about the "expected" value (see [stuartpb/dokku-rethinkdb-plugin#4](https://github.com/stuartpb/dokku-rethinkdb-plugin/issues/4), where an unexpected `"<no value>"` resulted in a check against both `"<no"` and `"value>"`).

## Plugin install scripts

### Re-runnability

Plugin install scripts are designed to work correctly when run multiple times.

### User-based switching

For tasks that involve modifications to the system and its environment, plushu plugin installation scripts suggest actions when run as the plushu user, and take the suggested actions when run as the root user. This allows a facility for custom tailoring (using the plushu user to install a plugin then taking alternative actions) and a facility for one-shot convenience (using the root user to just have the install script do everything).

The origins of this dichotomy come from needing root permissions for most system modifications (like adding startup scripts or user groups), but it is carried through for other tasks that the plushu user could technically do as well (specifically, installing dependency plugins).

## Plugin file structure

At runtime, plugins should store data in a directory under $PLUSHU_ROOT.