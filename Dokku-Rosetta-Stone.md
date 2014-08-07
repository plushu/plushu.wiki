Note that this is a **quick reference sheet** for the loosely-analogous differences between [Dokku][] and Plushu, **not** a series of find-and-replace rules. You should understand the differences in semantics before trying to translate from one to another.

[Dokku]: https://github.com/progrium/dokku

See [[Differences from Dokku]] for the full rundown of differences between the two.

## Commands

Also compared are the commands from the Heroku Toolbelt. Dokku commands dealing with plugins are performed as root with `/var/lib/dokku/plugins` as the working directory. `plushu` and `dokku` commands are based on an alias or script for sending commands to the server: see [[Client]].

| heroku | dokku | plushu |
| --- | --- | --- |
| `heroku plugins:install <url>` | `git clone <url> <plugin> && dokku plugins-install` | `plushu plugins:install <url>` |
| `heroku plugins:uninstall <plugin>` | `rm -rf <plugin>` | `plushu plugins:uninstall <plugin>` |
| `heroku plugins:update [plugin]` | `GIT_DIR=<plugin> git pull` | `plushu plugins:update <plugin>` |
| `heroku domains -a <app>` | `dokku url <app>` | `plushu domains:all <app>` |
| `heroku config --shell -a <app>` | `dokku config --shell <app>` | `plushu config <app>` |
| `heroku config -a <app>` | `dokku config <app>` | `plushu config:pretty <app>` |
| `heroku fork -a <srcapp> <destapp>` | *none* | `plushu apps:fork <srcapp> <destapp>` |
| `heroku apps:open -a <app>` | `xdg-open $(dokku url <app>)` | <code>xdg-open $(plushu domains:link &lt;app&gt; &#124; head -n 1)</code> |

## Variables and Locations

| dokku | plushu |
| --- | --- |
| `$DOKKU_ROOT` | `$PLUSHU_ROOT` |
| `$DOKKU_TRACE` | `$PLUSHU_TRACE` |
| `$PLUGIN_PATH` | `$PLUSHU_ROOT/plugins` |
| `$(sed "s#^$PLUGIN_PATH/(.*?)/[^/]\$"'#\1#' <<<"$0")` | `$PLUSHU_PLUGIN_NAME` |
| `pluginhook` | `$PLUSHU_ROOT/lib/runhook` |
| `$DOKKU_ROOT/$APP` | `$PLUSHU_ROOT/apps/$app` (for app config files)<br>`$PLUSHU_ROOT/repos/$app` (for Git repo) |
| `$DOKKU_ROOT/$APP/ENV` | `$PLUSHU_ROOT/apps/$app/config.env` |
| `$DOKKU_ROOT/$APP/CONTAINER` | `$PLUSHU_ROOT/apps/$app/proc/web.cid` |
| `$DOKKU_ROOT/tls` (newer versions)<br>`$DOKKU_ROOT/ssl` (older versions) | `$PLUSHU_ROOT/ssl` |
| `$DOKKU_ROOT/$APP/tls` (newer versions)<br>`$DOKKU_ROOT/$APP/ssl` (older versions) | `$PLUSHU_ROOT/apps/$app/ssl` |

## Hooks

Dokku implements some hook-like behaviors with commands. See [[Differences from Dokku#execution structure]] for the differences between how Dokku and Plushu execute plugins.

| Dokku command | Plushu hook |
| --- | --- |
| `dokku build` | `build-app` |
| `dokku release` | `release-app` |
| `dokku deploy` | `deploy-app` |
| `pluginhook docker-args` | `run-app-docker-opts` |
| `pluginhook post-deploy` | `vhost-app` (what post-deploy is used for in Dokku)<br>`deploy-app/99` (literal post-deploy) |
| `pluginhook install` | *install is not a hook* |