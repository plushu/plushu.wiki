Note that this is a **quick reference sheet** for the loosely-analogous differences between Dokku and Plushu, **not** a series of find-and-replace rules. You should understand the differences in semantics before trying to translate from one to another.

See [[Differences from Dokku]] for the full rundown of differences between the two.

| Dokku | Plushu |
| --- | --- |
| `$DOKKU_ROOT` | `$PLUSHU_ROOT` |
| `$DOKKU_TRACE` | `$PLUSHU_TRACE` |
| `$PLUGIN_PATH` | `$PLUSHU_ROOT/plugins` |
| `pluginhook` | `$PLUSHU_ROOT/lib/runhook` |
| `git clone $plugin && dokku plugins-install` | `plushu install $plugin` |
| `$DOKKU_ROOT/$APP` | `$PLUSHU_ROOT/apps/$app` (for app config files)<br>`$PLUSHU_ROOT/repos/$app` (for Git repo) |
| `$DOKKU_ROOT/$APP/ENV` | `$PLUSHU_ROOT/apps/$app/config.env` |
| `dokku url` | `plushu domains:all` |
| `dokku config --shell` | `plushu config` |
| `dokku config` | `plushu config:pretty` |