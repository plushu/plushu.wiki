The following is an exhaustive list of differences between plushu and Dokku.

## Project structure

- Each command in plushu (with few exceptions), including core commands, has its own plugin, with documentation.
  - Dokku mixes commands between its main script, its "core" plugin, and dedicated plugins.
- plushu provides all its features through small, modular plugins, each of which is maintained in a separate repository.
  - Dokku keeps everything in one repository, which includes all its Docker, Git, and nginx handling (with a note to "keep it small").

## Installation and Dependencies

- The core of plushu has no dependencies (apart from Bash and sometimes sudo).
  - Dokku has several dependencies that it sets up on install, and only expects to run in an Ubuntu environment.
- plushu's installation is a Bash script (that can be run immediately after downloading, making its "bootstrap script" two lines total).
  - Dokku's installation (after the significantly-heavier bootstrap script) is a Makefile.

## File structure

- plushu keeps all its files in the plushu root directory (/home/plushu by default), and symlinks any files that must be present elsewhere in the filesystem (eg. the man page and script in /bin).
  - Dokku copies its files into the filesystem and reads its plugins from /var/lib/dokku/plugins (although /home/dokku/plugins still exists after install).
- plushu, as a pattern, uses subdirectories more than Dokku.
  - Dokku frequently keeps unrelated files in the same directory as other special files with significant names.

## Plugin structure

- plushu plugins can implement a command as a "command" script, and/or subcommands as "subcommands/" scripts.
  - Dokku plugins can only implement commands by listening on a "commands" hook.
- plushu has a command to retrieve and install a plugin, and to (re)run a plugin's install script.
  - Dokku only has a "plugins-install" command that runs the "install" hook for every plugin every time it is run. Dokku does not include a mechanism to download plugins.
- All plushu commands run as the "plushu" user. plushu plugins will check for the presence of their dependencies in their install scripts, but dependencies are expected to be installed by root, outside of the plushu user-command system.
  - Dokku runs most commands as the "dokku" user, but special-cases the "plugins-install" command so it can run as root. Plugin install scripts may perform several operations that only work when expecting to be run as the superuser.
- plushu plugins keep their hook scripts in the "hooks" subdirectory. (For the purposes of this classification, "commands" and "install" scripts don't count as hooks.)
  - Dokku plugins are meant to use hook scripts for everything, so all hooks go in the plugin directory's root.

## Run structure

- plushu sets the plushu shell script as the login shell for the plushu user, so it applies to every login as plushu. `.ssh/authorized_keys` is used as it would be for any other user.
  - Dokku uses [sshcommand][] to explicitly set the dokku shell script as a command for each key in `.ssh/authorized_keys`. Any key added to the file by other means will not start in the context of the Dokku script.
- plushu runs hook scripts found via file globbing, individually.
  - Dokku uses [pluginhook][] to call its hooks, piping the output of each script into the next one.

[sshcommand]: https://github.com/progrium/sshcommand
[pluginhook]: https://github.com/progrium/pluginhook

## Obvious things

- Names that start with "dokku" or "DOKKU_" in Dokku start with "plushu" or "PLUSHU_" in plushu.
