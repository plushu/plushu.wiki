An App Container is a container that follows the pattern of containers built by [buildstep][].

[buildstep]: https://github.com/progrium/buildstep

App containers have:

- A '/app' directory containing the built app
- A '/app/profile.d' directory containing scripts to run to produce the app's environment
- A '/exec' script to execute commands with the same environment as the app
- A '/start' command to start processes defined in the Procfile (named as the first argument)

See https://github.com/progrium/buildstep/blob/master/stack/builder for how buildstep creates this container layout.