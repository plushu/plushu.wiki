## Dependency / Integration plugins

- plushu/plushu-dokku-plugins-plugin
  - Emulates Dokku environment for Dokku plugins to the best of its ability.

## App Ecosystem plugins

App ecosystem plugins that deal with [[App Container]]s depend on plushu/plushu-docker.

- plushu/plushu-config
  - Configures environment variables for apps.
- plushu/plushu-release-env
  - Adds a sourceable file of environment variables to profile.d in an [[App Container]].
- plushu/plushu-start-web-deploy
  - Runs a built [[App Container]] locally.
- plushu/plushu-nginx-vhost
  - Runs an Nginx instance as a virtual host interface for locally-running [[App Container]]s.
- plushu/plushu-apps
  - Implements `delete`, `run`, `url`, and `logs` subcommands for interacting with apps and app containers.
- plushu/plushu-addons
  - Provides a system for running concurrent, attached services for an app.
  - Depends on plushu/plushu-docker
  - See the [[Addon Index]] for a list of addon services.
- plushu/plushu-backup
  - Backs up configurations for apps.
- plushu/plushu-apps
  - Miscellaneous app management sub-commands (delete, url, run, logs)

## Meta-Package plugins

- plushu/plushu-dokku
  - Installs all of:
    - plushu/plushu-docker
    - plushu/plushu-git-hooking
    - plushu/plushu-git-receive-app
    - plushu/plushu-buildstep
    - plushu/plushu-release-env
    - plushu/plushu-deploy-runlocal
    - plushu/plushu-nginx-vhost
    - plushu/plushu-config
    - plushu/plushu-backup
    - plushu/plushu-apps
  - If you need compatibility with plugins developed for Dokku, plushu/plushu-dokku-plugins-plugin should be installed separately.
