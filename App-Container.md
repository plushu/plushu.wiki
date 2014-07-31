An App Container is a container that follows the pattern of containers built by [buildstep][].

[buildstep]: https://github.com/progrium/buildstep

Special locations in app containers:

- `/app` directory containing the built app
- `/app/.profile.d` directory containing scripts to run to produce the app's environment
- `/exec` script to execute commands with the same environment as the app
- `/start` script to start processes defined in the Procfile (named as the first argument)

See https://github.com/progrium/buildstep/blob/master/stack/builder for how buildstep creates this container layout.