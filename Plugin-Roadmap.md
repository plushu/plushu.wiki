## Dependency / Integration plugins

- plushu/plushu-dokku-plugins-plugin
  - Emulates Dokku environment for Dokku plugins to the best of its ability.

## App Ecosystem plugins

App ecosystem plugins that deal with [[App Container]]s depend on plushu/plushu-docker.

- plushu/plushu-cavanagh
  - Container App Virtualization Applying Nginx As Global Host
  - Runs an Nginx container (stuartpb/cavanagh) as a virtual host interface for locally-running [[App Container]]s.
  - Fancy-pants name because, at this point, it's getting hard to have short, descriptive names to describe differences.
- stuartpb/plushu-ianblack
  - Interface Applying Node.js By Linking Application Container Kvolumes
  - Runs a Node.js app in a container (stuartpb/ianblack) as a virtual host interface for locally-running [[App Container]]s.
- plushu/plushu-apps
  - Implements `delete`, `run`, `url`, and `logs` subcommands for interacting with apps and app containers.
- plushu/plushu-addons
  - Provides a system for running concurrent, attached services for an app.
  - Depends on plushu/plushu-docker
  - See the [[Addon Index]] for a list of addon services.
- plushu/plushu-backup
  - Backs up configurations for apps.
- plushu/plushu-logs
  - Dedicated plugin for proper logging (may reach out to another plugin for specifically logging apps).
  - See https://github.com/plushu/plushu-apps/issues/1
- plushu/plushu-checking-start-web-deploy
  - Deploy with a pre-check and timed failover a la https://github.com/broadly/dokku
  - Testing, waiting, and deploying might be factored into multiple plugins

## Heroku-parity plugins

- plushu/plushu-releases
  - Saves old app releases for rollback.
- plushu/plushu-certs
  - Manages app certificates.
- plushu/plushu-keys
  - Manages authentication keys.
  - This would be added to core were there not equally reasonable advanced alternative authorized_keys management strategies for multi-user ecosystems
- plushu/plushu-auth, plushu/plushu-sharing, plushu/plushu-members, plushu/plushu-orgs
  - Potential multi-user-ecosystem plugins.

## Random name generation plugins

These enable `apps:create` without an app name: without any installed, this is an error case

- plushu/plushu-pwgen-randomname
  - Requires pwgen, uses `pwgen -A0N1`
- plushu/plushu-dict-words-randomname
  - Requires /usr/dict/words, pulls random words from it
- plushu/plushu-numbers-randomname
  - Uses random numbers as names.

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

- plushu/plushu-plusku
  - Installs all of:
    - plushu/plushu-docker
    - plushu/plushu-git (*not* the hooking one, this is one of the key differences)
    - plushu/plushu-git-receive-app
    - plushu/plushu-buildstep
    - plushu/plushu-release-env
    - plushu/plushu-deploy-runlocal
    - plushu/plushu-nginx-vhost
    - plushu/plushu-config
    - ~~plushu/plushu-backup~~ screw the backup plugin
    - plushu/plushu-apps
    - plushu/plushu-addons