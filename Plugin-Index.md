## Dependency / Integration plugins

- plushu/plushu-docker
  - Provides plushu integration with Docker.
- plushu/plushu-git-hooking
  - Implements git-shell commands for git repositories, setting them up so they will call out to hooks for other plugins.

## App Ecosystem plugins

- plushu/plushu-git-receive-app
  - Calls the `build`, `release`, and `deploy` hooks when a plugin is received via Git.
  - Depends on plushu/plushu-git-hooking
- plushu/plushu-buildstep
  - Builds an [[App Container]] by loading a tarfile into progrium/buildstep.

See [[Plugin Roadmap]] for more

## Meta-Package plugins

See [[Plugin Roadmap]]