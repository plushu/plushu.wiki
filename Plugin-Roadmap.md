## Dependency / Integration plugins

- plushu/plushu-dokku-plugins-plugin
  - Emulates Dokku environment for Dokku plugins to the best of its ability.

## App Ecosystem plugins

App ecosystem plugins that deal with [[App Container]]s depend on plushu/plushu-docker.

- plushu/plushu-nginx (container version)
  - Container App Virtualization Applying Nginx As Global Host
  - Runs Nginx in a container - uses configs that are compatible with the current nginx plugindifferences.
- stuartpb/plushu-plusku-node-vhost
  - Experimental Nginx alternative that reads the apps directory directly and provides vhosting accordingly
  - Runs a Node.js app in a container (stuartpb/plusku-node-vhost) as a virtual host interface for locally-running [[App Container]]s.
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
  - Requires /usr/share/dict/words, pulls random words from it
- plushu/plushu-numbers-randomname
  - Uses random numbers as names.
