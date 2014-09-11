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

## $PLUSHU_DIR

The root for plugins to use for their configuration. The key difference between this and $PLUSHU_ROOT (which is this variable's initial value) is that super-plugins may change the value of $PLUSHU_DIR, so anything that is specific to *an instance* of a plugin should be defined on a basis of $PLUSHU_DIR; anything that must be local to *the entire Plushu installation* (eg. something that applies system-wide) should use $PLUSHU_ROOT.

## $PLUSHU_PLUGINS_DIR

The directory for plugins. This should be equivalent to $PLUSHU_DIR/plugins.

## plushook

The script that runs hook scripts across Plushu plugins.

In developer discussions, "plushook" is sometimes used as a verb to mean "using plushook to call a hook in all plugins".