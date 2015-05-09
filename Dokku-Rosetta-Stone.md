This is a **quick reference sheet** for the loosely-analogous differences [Dokku][] and Plushu implement plugins and apps.

[Dokku]: https://github.com/progrium/dokku

See the [Plusku Rosetta Stone](https://github.com/plushu/plusku/wiki/Plusku-Rosetta-Stone) for the interface differences between Plushu, Dokku, and the Heroku Toolbelt.

This is **not** a series of find-and-replace rules. You should understand the differences in semantics before trying to translate from one to another.

[Dokku]: https://github.com/progrium/dokku

See [[Differences from Dokku]] for the full rundown of differences between the two.

## Variables and Locations

| dokku | plushu |
| --- | --- |
| `$DOKKU_ROOT` | `$PLUSHU_ROOT` (core assets) or `$PLUSHU_DIR` (user content) |
| `$DOKKU_TRACE` | `$PLUSHU_TRACE` |
| `$PLUGIN_PATH` | `$PLUSHU_PLUGINS_DIR` |
| `$(sed "s#^$PLUGIN_PATH/(.*?)/[^/]\$"'#\1#' <<<"$0")` | `$PLUSHU_PLUGIN_NAME` |
| `pluginhook` | `$PLUSHU_ROOT/lib/plushook` |
| `$DOKKU_ROOT/$APP` | `$PLUSHU_DIR/apps/$app` (for app config files)<br>`$PLUSHU_ROOT/repos/$app` (for Git repo) |
| `$DOKKU_ROOT/$APP/ENV` | `$PLUSHU_DIR/apps/$app/config.env` |
| `$DOKKU_ROOT/$APP/CONTAINER` | `$PLUSHU_DIR/apps/$app/proc/web.cid` |
| `$DOKKU_ROOT/tls` (newer versions)<br>`$DOKKU_ROOT/ssl` (older versions) | `$PLUSHU_DIR/ssl` |
| `$DOKKU_ROOT/$APP/tls` (newer versions)<br>`$DOKKU_ROOT/$APP/ssl` (older versions) | `$PLUSHU_DIR/ssl/$app` |

## Hooks

Dokku implements some hook-like behaviors with commands. See [[Differences from Dokku#execution structure]] for the differences between how Dokku and Plushu execute plugins.

Plushu plugin hook scripts use numbering to decide order within a hook's execution rather than having "pre-" or "post-" hooks. See [[Hooks]].

| Dokku command | Plushu hook |
| --- | --- |
| `pluginhook pre-build` | [(early)](#hook-order) [Build hooks](#build-hooks)  |
| `dokku build` | `build-app-tar` |
| `pluginhook post-build` | `built-app` |
| `pluginhook pre-release` | [(early)](#hook-order) `release-app` |
| `dokku release` | `release-app` |
| `pluginhook post-release` | [(late)](#hook-order) `release-app` |
| `pluginhook pre-deploy` | [(early)](#hook-order) `deploy-app` |
| `dokku deploy` | `deploy-app` |
| `pluginhook post-deploy` | `vhost-app` (see below) |
| `pluginhook docker-args` | `run-app-docker-opts` |
| `pluginhook install` | *install is not a hook* |

### Hook order

All hook scripts in Plushu are ordered. Rather than using a separate pre- or post- hook, you can simply number a hook script higher than another to do something before another phase of the hook (this is why Plushu doesn't have "pre-" or "post-" hooks).

### Build hooks

There are multiple hooks that can build an app: any plugin that has to do something before, or after, an app is built usually is more accurately tied to another part of the lifecycle, such as `receive-app` or `release-app`.

App source receiving modules will use one of `build-app-tar` or `build-app-dir` depending on which better suits the mechanism by which they unpack their received source. For git-apps, if the Git repo does not use submodules (and the `BUILD_KEEP_GIT_DIR` variable is not set), the commit will be passed to `build-app-tar` from `git archive`: otherwise, it will be cloned, and the directory it is cloned to will be passed to `build-app-dir`.

After an app is built by either mechanism, the `built-app` hook is called.

### `post-deploy` and `vhost-app`

Dokku uses `post-deploy` as the hook to configure virtual hosting for Nginx. In Plushu, this behavior has its own `vhost-app` hook. Behaviors that *should* come after the deployment of an app (regardless of whether or not it will be started and vhosted on the local system) can be performed by using a numbered `deploy-app` hook.