## Dependency / Integration plugins

- [plushu/plushu-docker](https://github.com/plushu/plushu-docker)
  - Provides Plushu integration with Docker.
- [plushu/plushu-nginx](https://github.com/plushu/plushu-nginx)
  - Provides Plushu integration with Nginx.
- [plushu/plushu-git-hooking](https://github.com/plushu/plushu-git-hooking)
  - Implements git-shell commands for git repositories, setting them up so they will call out to hooks for other plugins.

## Core App Ecosystem plugins

App ecosystem plugins that deal with [[App Container]]s depend on [plushu/plushu-docker](https://github.com/plushu/plushu-docker).

- [plushu/plushu-config](https://github.com/plushu/plushu-config)
  - Provides configurable environment variables for apps.
- [plushu/plushu-git-receive-app](https://github.com/plushu/plushu-git-receive-app)
  - Calls the `build`, `release`, and `deploy` hooks when a plugin is received via Git.
  - Depends on [plushu/plushu-git-hooking](https://github.com/plushu/plushu-git-hooking)
- [plushu/plushu-buildstep](https://github.com/plushu/plushu-buildstep)
  - Builds an [[App Container]] by loading a tarfile into [progrium/buildstep](https://github.com/progrium/buildstep).
- [plushu/plushu-release-env](https://github.com/plushu/plushu-release-env)
  - Adds a sourceable file of environment variables to .profile.d in an [[App Container]].
- [plushu/plushu-start-web-deploy](https://github.com/plushu/plushu-start-web-deploy)
  - Runs a built [[App Container]] locally.
- [plushu/plushu-nginx-app-vhosts](https://github.com/plushu/plushu-nginx-app-vhosts)
  - Runs an Nginx instance as a virtual host interface for locally-running [[App Container]]s.
- [plushu/plushu-domains](https://github.com/plushu/plushu-domains)
  - Configures domains to make apps available on.
- [plushu/plushu-app-name-domain](https://github.com/plushu/plushu-app-name-domain)
  - Provides the default domain for an app based on its name.

See [[Plugin Roadmap]] for more

## Meta-Package plugins

See [[Plugin Roadmap]]