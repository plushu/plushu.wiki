## Dependency / Integration plugins

- plushu/plushu-dokku-plugins-plugin
  - Emulates Dokku environment for Dokku plugins to the best of its ability.

## App Ecosystem plugins

- plushu/plushu-git-receive-app
  - Calls the `build`, `release`, and `deploy` hooks when a plugin is received via Git.
  - Depends on plushu/plushu-git-hooking
- plushu/plushu-buildstep
  - Builds a tarfile in a progrium/buildstep Docker container.
  - Depends on plushu/plushu-docker
- plushu/plushu-release-env
  - Adds a sourceable file of environment variables to
- plushu/plushu-apps
  - Implements `delete`, `run`, `url`, and `logs` subcommands for interacting with apps and app containers.
- plushu/plushu-addons
  - Provides a system for running concurrent, attached services for an app.
  - Depends on plushu/plushu-docker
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
