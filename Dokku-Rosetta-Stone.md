See also [[Differences from Dokku]]

| Dokku | Plushu |
| --- | --- |
| `$DOKKU_ROOT` | `$PLUSHU_ROOT` |
| `pluginhook` | `$PLUSHU_ROOT/lib/runhook` |
| `$DOKKU_ROOT/$APP` | `$PLUSHU_ROOT/apps/$app` (for app config files)<br>`$PLUSHU_ROOT/repos/$app` (for Git repo)
| `dokku url` | `plushu domains:all` |
| `dokku config --shell` | `plushu config` |
| `dokku config` | `plushu config:pretty` |