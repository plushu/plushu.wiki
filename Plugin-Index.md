
## Dependency / Integration plugins

- plushu/plushu-docker
  - Provides plushu integration with Docker.
- plushu/plushu-dokku-compat

## App Ecosystem plugins

- plushu/plushu-app-lifecycle
  - Implements the `receive`, `build`, `release`, and `deploy` commands, running their respective hooks for other plugins.
- plushu/plushu-apps
  - Implements `delete`, `run`, `url`, and `logs` subcommands for interacting with apps and app containers.
- plushu/plushu-git-receive
  - Implements git-shell commands for interacting with app git directories.
- plushu/plushu-addons
  - Provides a system for running concurrent, attached services for an app.
  - See the [[Addon Index]] for a list of addon services.

## Meta-Package plugins

- plushu/plushu-dokku
  - Installs all of:
    - plushu/plushu-docker
    - plushu/plushu-git-receive
    - plushu/plushu-receive-app
    - plushu/plushu-container-buildstep
    - plushu/plushu-release-env
    - plushu/plushu-deploy-runcontainer
    - plushu/plushu-nginx-vhost (as "nginx-vhost")
    - plushu/plushu-config
    - plushu/plushu-backup (as "backup")
    - plushu/plushu-apps
    - plushu/plushu-dokku-compat
