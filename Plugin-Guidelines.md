## Install scripts

### Re-runnability

Plugin install scripts are designed to work correctly when run multiple times.

### User-based switching

For tasks that involve modifications to the system and its environment, plushu plugin installation scripts suggest actions when run as the plushu user, and take the suggested actions when run as the root user. This allows a facility for custom tailoring (using the plushu user to install a plugin then taking alternative actions) and a facility for one-shot convenience (using the root user to just have the install script do everything).

The origins of this dichotomy come from needing root permissions for most system modifications (like adding startup scripts or user groups), but it is carried through for other tasks that the plushu user could technically do as well (specifically, installing dependency plugins).

## File structure

At runtime, plugins should store data in a directory under $PLUSHU_ROOT.

## Self-referencing

Plugins should use $PLUSHU_PLUGIN_NAME to refer to themselves. This allows the plugin to be installed under a different name and still operate correctly.

## Interoperation

Plugins should call out to functionality in other plugins with a named hook via $PLUSHU_ROOT/lib/runhook. Plugins should *never* specifically look for something in another plugin (except for checking for the presence of dependencies in installation).
