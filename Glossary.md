## Plushu

The core system that handles plugins as a shell.

## `plushu`

`plushu` (when spelled lowercased and monospaced) usually refers to the base `plushu` script that provides the `plushu` shell. It may also refer to the default `plushu` user.

## Plugin

A directory read by Plushu and other plugins to provide various behaviors.

### super-plugin 

A plugin that controls an alternate set of sub-plugins, outside the main $PLUSHU_ROOT/plugins context.

### sub-plugin

A plugin that doesn't reside in the main plugins/ directory. The hooks and scripts of a sub-plugin are called by a super-plugin under certain circumstances (eg. namespaces or credentials being met).

## Pluchu

A client script for connecting to systems defined by a fixed Git remote name via SSH.

## Plusku

A suite of Plushu plugins that provide an app ecosystem akin to Dokku.

## $PLUSHU_ROOT

The directory to which Plushu is installed, /home/plushu by default.

## plushook

The script that runs hook scripts across Plushu plugins.

In developer discussions, "plushook" is sometimes used as a verb to mean "using plushook to call a hook in all plugins".