Note that this is a **quick reference sheet** for the loosely-analogous differences between [Dokku][] and Plushu, **not** a series of find-and-replace rules. You should understand the differences in semantics before trying to translate from one to another.

[Dokku]: https://github.com/progrium/dokku

See [[Differences from Dokku]] for the full rundown of differences between the two.

## Commands

| dokku | plushu |
| --- | --- |
| `git clone $plugin && dokku plugins-install` | `plushu install $plugin` |
| `dokku url` | `plushu domains:all` |
| `dokku config --shell` | `plushu config` |
| `dokku config` | `plushu config:pretty` |

## Variables and Locations

| dokku | plushu |
| --- | --- |
| `$DOKKU_ROOT` | `$PLUSHU_ROOT` |
| `$DOKKU_TRACE` | `$PLUSHU_TRACE` |
| `$PLUGIN_PATH` | `$PLUSHU_ROOT/plugins` |
| <code>$(echo "$0" &#124; sed "s#$PLUGIN_PATH/(.*?)/$1"'#\1#')</code> | `$PLUSHU_PLUGIN_NAME` |
| `pluginhook` | `$PLUSHU_ROOT/lib/runhook` |
| `$DOKKU_ROOT/$APP` | `$PLUSHU_ROOT/apps/$app` (for app config files)<br>`$PLUSHU_ROOT/repos/$app` (for Git repo) |
| `$DOKKU_ROOT/$APP/ENV` | `$PLUSHU_ROOT/apps/$app/config.env` |
| `$DOKKU_ROOT/$APP/URL` | `<("$PLUSHU_ROOT/plugins/app-name-domain/hooks/apps-domains" "$app")` **(just kidding, never actually do this)** |
| `$DOKKU_ROOT/$APP/CONTAINER` | `$PLUSHU_ROOT/apps/$app/proc/web.cid` |
| `$DOKKU_ROOT/tls` (newer versions)<br>`$DOKKU_ROOT/ssl` (older versions) | `$PLUSHU_ROOT/ssl` |
| `$DOKKU_ROOT/$APP/tls` (newer versions)<br>`$DOKKU_ROOT/$APP/ssl` (older versions) | `$PLUSHU_ROOT/apps/$app/ssl` |

## Hooks

Dokku implements some hook-like behaviors with commands. See [[Differences from Dokku#execution structure]] for the differences between how Dokku and Plushu execute plugins.

| Dokku command | Plushu hook |
| --- | --- |
| `dokku build` | `build` |
| `dokku release` | `release` |
| `dokku deploy` | `deploy` |
| `pluginhook post-deploy` | `vhost` (what post-deploy is used for in Dokku)<br>`deploy/99` (literal post-deploy) |