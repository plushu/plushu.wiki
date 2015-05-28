## Naming and Factoring

Plushu plugins are meant to be glue between other system components. If you're doing something that merits a creative name, you should make it separate to Plushu and then create a Plushu plugin that hooks into it (possibly via a Docker container).

Plugin names should simply, but unambiguously, describe what they provide (if they provide a command and/or set of subcommands, the name should be the command/set's name). `plushu-git-receive-warn-no-master` is pretty much the longest plugin name that could have any hope of being considered reasonable: past that, and you're probably making something too complicated to be a plugin by itself (consider starting a separate project for it and gluing to it with a lightweight Plushu plugin).

Similarly, Plushu plugin repo names should be prefixed with `plushu-` (it gets stripped off when installing), and Plushu projects that are *not* plugins should *not* be `plushu-` prefixed (except for components like services, which should also be `-service` suffixed).

Ending the project name with `-plugin` (which is also stripped by the installer) is case-by-case discretionary, for when just `plushu-` followed by the name sounds like something that the repository would contain (such as `plushu-plugins-plugin` over `plushu-plugins`).

The order of components in a plugin's name (eg. `plushu-app-nginx-upstream-docker` vs `plushu-docker-upstream-app-nginx`) should loosely try to go in order of parts that are less likely to have variants to parts more likely to have variants, with closely-tied name components (like `nginx-upstream`) close together. However, it's not worth bikeshedding or renaming a plugin if these guesses end up being off the mark.

It's only worth renaming a plugin when the name would be better suited to a new plugin, and has become inaccurate for what the plugin actually does. When performing a rename under these circumstances, you may address other issues (such as `plushu-release-env` adding `app` when renaming to `plushu-release-app-profile` to accurately reflect that it does not implement the separately-defined `env` hooks). If a plugin's name isn't great, but it's unambiguous relative to other plugins that exist (or are being written), it should keep its legacy name.

## Install scripts

### Re-runnability

Plugin install scripts are designed to work correctly when run multiple times.

### User-based switching

For tasks that involve modifications to the system and its environment, plushu plugin installation scripts suggest actions when run as the plushu user, and take the suggested actions when run as the root user. This allows a facility for custom tailoring (using the plushu user to install a plugin then taking alternative actions) and a facility for one-shot convenience (using the root user to just have the install script do everything).

The origins of this dichotomy come from needing root permissions for most system modifications (like adding startup scripts or user groups), but it is carried through for other tasks that the plushu user could technically do as well (specifically, installing dependency plugins).

## Profiles

Profile scripts should **only** export variables for directories managed by that plugin. Any other functionality meant to alter `plushu`'s behavior must be implemented in a `pre-opts`, `pre-commands`, or `commands` script.

## Options

Pre-command options are **global options** that are meant to apply to **all commands**. Plugins should **only** use `pre-opts`, `long-opts`, or `short-opts` to handle pre-command options for **other plugins**. Any options to your own plugins should be handled **by that plugin's commands**, as options that come *after* the command.

Option scripts should check that "$1" is of a format that applies to their plugin (as it's possible the option may be stripped by another plugin's script - you may want to emit a warning in that case).

Short options that only listen for a single character (ie. a flag) should re-set the option with only their character removed, if there are more characters in the option:

```bash
set -- "-${1:2}" "${@:2}"
```

Options should be ready to encounter their option multiple times, either overwriting or adding to previous invocations of the option.

## Commands

Plugins should make their commands available via a `command` script or `subcommands`.

Plugins should use a "commands" Bash script (the file gets [sourced](http://www.gnu.org/software/bash/manual/bashref.html#Bourne-Shell-Builtins) from Bash, not executed) to implement multiple commands that are not namespaced to the plugin, *if they have a very good reason to do so.* (For instance, plushu-git uses `commands` to provide the three Git commands allowed by git-shell.) Note that `commands` scripts are not sourced if an a plugin provides a `command` or `subcommands` script that handles the command.

Plugins should use a "pre-commands" Bash script (which, like `commands`, gets sourced and not executed) to make changes to or override aspects of Plushu's handling of plugin commands and subcommands, again, *only if they have a very good reason to do so.*

Plugins can also use `pre-commands` to intercept a specific command and wrap/hook its behavior: this should be taken as a sign that the plugin whose command is being intercepted is probably missing a call to `plushook` where it needs one, and the addition of that appropriate hook  should be proposed to that plugin's maintainers instead.

If a `commands` or `pre-commands` script handles the command, it should export (not just set, so plushook calls will see it) a string as `PLUSHU_COMMAND_HANDLED` (preferably to the name of the command that was handled). This stops Plushu from running the next phases of command handling (looking up `command` or `subcommands` scripts and/or sourcing `commands` scripts) and inhibits the error message that comes up when a command is not found.

`commands` and `pre-commands` are executed in a similar order to hooks (numbered pre-commands, numberless pre-commands, numberless commands, numbered commands), except that a matching `command` or `subcommands` script will preempt the execution of `commands` scripts.

## File structure

At runtime, plugins should store data in a directory under $PLUSHU_ROOT or $PLUSHU_DIR (see the [[Glossary]] for the difference).

## Self-referencing

Plugins should use $PLUSHU_PLUGIN_NAME to refer to themselves. This allows the plugin to be installed under a different name and still operate correctly.

Similarly, plugins should use the $PLUSHU_PLUGINS_PATH variable for the path to their installation root.

## Hooking

Plugins should make any component of their actions that another plugin may want to hook into available with a named hook. If other plugins need to do something before and after, the plugin should do its own task by including a script for the hook itself. (If a plugin needs more information that isn't being made available to the hook, that's a sign that something's poorly factored.)

Hooks encapsulate an *entire* task, not just the steps before or after it. You should never have a "post-something" hook in Plushu.

### Numbering conventions

- 05: Setting early defaults
- 10: Initialization
- 25: Non-destructive actions / things that have to be done before something is moved or deleted
- 50: Operations that move or delete something
- 75: Things that have to be done after something is moved or deleted
- 99: Final overrides (eg. user configured environment variables in plushu-config, which should overrule any plugin's provided vars)

## Interoperation

Plugins should call out to functionality in other plugins with a named hook via $PLUSHU_ROOT/lib/plushook. Plugins should *never* specifically look for something in another plugin (except for checking for the presence of dependencies in installation).