The following is an in-depth guide to the differences between Plushu and Dokku.

See [[Dokku Rosetta Stone]] for a quick reference including some of the more trivial differences.

## Project structure

- Each command in Plushu (with few exceptions), including core commands, has its own plugin, with documentation.
  - Dokku mixes commands between its main script, its "core" plugin, and dedicated plugins.
- The core of Plushu contains only the framework for managing plugins and their commands: any further functionality is maintained outside the core repository in separate plugin(s).
  - The base Dokku project includes a system to receive apps via Git, build them as Docker containers, and virtual-host them with Nginx.

## Installation and Dependencies

- The core of Plushu has no dependencies (apart from Bash and other core utils, and Git for plugin installation).
  - Dokku has several dependencies that it sets up on install, and only expects to run in an Ubuntu environment.
- Plushu's installation is a Bash script (that can be run immediately after downloading, making its "bootstrap script" two lines total).
  - Dokku's installation (after the significantly-heavier bootstrap script) is a Makefile.

## File structure

- Plushu keeps all its files in the plushu root directory (/home/plushu by default), and symlinks any files that must be present elsewhere in the filesystem (eg. the man page and script in /bin).
  - Dokku copies its files into the filesystem and reads its plugins from /var/lib/dokku/plugins (although /home/dokku/plugins still exists after install).
- Plushu, as a pattern, uses subdirectories more than Dokku.
  - Dokku frequently keeps unrelated files in the same directory as other special files with significant names.

## Style / Code conventions

- Plushu, in general, outputs less than Dokku.
  - Dokku's `config` commands outputs usage with (some) errors.
    - Plushu's `config` errors only list the error.
  - Dokku's `config:set` and `config:unset` commands output the changed variables.
    - Plushu's stay quiet.
  - Dokku's `config` prints an error (and exits non-zero) when an app has no config vars.
    - Plushu outputs nothing when an app has no config to output.
  - Dokku's `config`'s normal output starts with "=== $APP config vars ===" and is followed by a colon-separated and space justified list.
    - Plushu's `config` output is shell-compatible pairs (which Dokku only does with `config --shell`), and its justified-and-colon-separated output (`config:pretty`) has no header.
- Plushu outputs error messages to stderr.
  - Dokku outputs error messages to stdout.
- Plushu uses UPPERCASE for variables that come from / are exported to the environment, and lowercase for script-local variables.
  - Dokku uses UPPERCASE for both environment and script variables, with the occasional lowercase script variable name.

## Plugin structure

- Plushu plugins can implement a command as a "command" script, and/or subcommands as "subcommands/" scripts.
  - Dokku plugins can only implement commands by listening on a "commands" hook.
- Plushu has a command to retrieve and install a plugin, and to (re)run a plugin's install script.
  - Dokku only has a "plugins-install" command that runs the "install" hook for every plugin every time it is run. Dokku does not include a mechanism to download plugins.
- Plushu doesn't change the user running it. Plugin installation is expected to be run by root (if necessary), and the rest of the commands are expected to be run via the "plushu" user.
  - Dokku uses sudo to re-run itself as the "dokku" user, to drop root privileges, except in the case of the "plugins-install" command.
- Plushu plugins keep their hook scripts in the "hooks" subdirectory. (For the purposes of this classification, "commands" and "install" scripts don't count as hooks.)
  - Dokku plugins are meant to use hook scripts for everything, so all hooks go in the plugin directory's root.
- Plushu calls hooks for functionality implemented by plugins.
  - Dokku uses re-entrant commands for its "core" functions, and runs "hook" scripts in these commands for other plugins to add.
- Plushu uses README files in plugins for help.
  - Dokku has every plugin listen for the "help" command and output some usage directions for its implemented commands separately.

## Git

- Plushu keeps Git repositories in a "repos" directory.
  - Dokku keeps repositories in $DOKKU_ROOT.
- Plushu links repositories to a static set of hooks, which call out to Plushu hooks in other plugins.
  - Dokku initializes each repository with a hard-coded hook specific to that repo.
- Plushu uses git-archive to transfer repositories that don't use submodules into the build container, and uses a light clone with git submodule init for repositories with submodules.
  - Dokku uses a full git clone for everything.

## App lifecycle

- Plushu keeps app info in an app directory under $PLUSHU_ROOT/apps.
  - Dokku keeps app info
- Plushu runs Docker containers in attached mode where possible, using cidfiles to track the container ID.
  - Dokku runs containers detached so their IDs will be returned via stdout, then waits/attaches to the container afterward.
- Plushu saves image IDs to identify images.
  - Dokku saves images with "dokku/" + the name of the app.
- Plushu cleans up images/containers as soon as possible.
  - Dokku creates several images and containers in the course of receiving an app, then "cleans up" by deleting all exited containers or unnamed images the next time a build starts.
- Plushu uses a Docker/systemd/Foreman-compatible env list (named "config.env") for the configured environment.
  - Dokku uses a script with a series of "export" statements (named "ENV").
- Plushu determines the domains to virtual-host an app on via hook. The domain, or list of domains, can be read by running `plushu domains:all`. Plushu does not write these domains to a file beyond plushu-nginx-app-vhosts writing them in the app's nginx.conf.
  - Dokku, in its post-deploy configuration for an app, chooses a single domain, akin to the default name defined by plushu-app-name-domain, and writes this to `$DOKKU_ROOT/$APP/URL`. Running `dokku url $APP` will read the contents of this file.
  - Running `"$PLUSHU_ROOT/plugins/app-name-domain/hooks/apps-domains" "$app"` will give the default domain for an app, akin to what would be written to `$DOKKU_ROOT/$APP/URL` in Dokku. However, that would be extremely brittle, so you should never actually do it. (If you need a single domain for the app, that's a sign you're doing something wrong.)

## Execution structure

- Plushu sets the plushu shell script as the login shell for the plushu user, so it applies to every login as plushu. `.ssh/authorized_keys` is used as it would be for any other user.
  - Dokku uses [sshcommand][] to explicitly set the dokku shell script as a command for each key in `.ssh/authorized_keys`. Any key added to the file by other means will not start in the context of the Dokku script.
- Plushu runs hook scripts found via file globbing, individually.
  - Dokku uses [pluginhook][] to call its hooks, piping the output of each script into the next one.
- Hooks in plushu can be granularly ordered by placing numbered files in a subdirectory with the hook's name.
  - Dokku / pluginhook expects plugins to be numbered, and uses plugin names for priority.

[sshcommand]: https://github.com/progrium/sshcommand
[pluginhook]: https://github.com/progrium/pluginhook