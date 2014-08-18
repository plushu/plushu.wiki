This is a **quick reference sheet** for the loosely-analogous differences [Dokku][] and Plushu implement plugins and apps.

[Dokku]: https://github.com/progrium/dokku

See the [Plusku Rosetta Stone](https://github.com/plushu/plusku/wiki/Plusku-Rosetta-Stone) for the interface differences between Plushu, Dokku, and the Heroku Toolbelt.

This is **not** a series of find-and-replace rules. You should understand the differences in semantics before trying to translate from one to another.

[Dokku]: https://github.com/progrium/dokku

See [[Differences from Dokku]] for the full rundown of differences between the two.

## Variables and Locations

| dokku | plushu |
| --- | --- |
| `$DOKKU_ROOT` | `$PLUSHU_ROOT` |
| `$DOKKU_TRACE` | `$PLUSHU_TRACE` |
| `$PLUGIN_PATH` | `$PLUSHU_ROOT/plugins` |
| `$(sed "s#^$PLUGIN_PATH/(.*?)/[^/]\$"'#\1#' <<<"$0")` | `$PLUSHU_PLUGIN_NAME` |
| `pluginhook` | `$PLUSHU_ROOT/lib/plushook` |
| `$DOKKU_ROOT/$APP` | `$PLUSHU_ROOT/apps/$app` (for app config files)<br>`$PLUSHU_ROOT/repos/$app` (for Git repo) |
| `$DOKKU_ROOT/$APP/ENV` | `$PLUSHU_ROOT/apps/$app/config.env` |
| `$DOKKU_ROOT/$APP/CONTAINER` | `$PLUSHU_ROOT/apps/$app/proc/web.cid` |
| `$DOKKU_ROOT/tls` (newer versions)<br>`$DOKKU_ROOT/ssl` (older versions) | `$PLUSHU_ROOT/ssl` |
| `$DOKKU_ROOT/$APP/tls` (newer versions)<br>`$DOKKU_ROOT/$APP/ssl` (older versions) | `$PLUSHU_ROOT/ssl/$app` |

## Hooks

Dokku implements some hook-like behaviors with commands. See [[Differences from Dokku#execution structure]] for the differences between how Dokku and Plushu execute plugins.

Plushu allows hooks to be optionally numbered when their behaviors rely on hooks being executed in a certain order. See [[Hooks]].

| Dokku command | Plushu hook |
| --- | --- |
| `pluginhook pre-build` | `pre-build-app-tar` or `pre-build-app-dir` |
| `dokku build` | `build-app-tar` |
| `pluginhook post-build` | `build-app-tar` or `build-app-dir` |
| `pluginhook pre-build` | `pre-release-app` |
| `dokku release` | `release-app` |
| `pluginhook post-release` | `release-app` |
| `pluginhook pre-deploy` | `pre-deploy-app` |
| `dokku deploy` | `deploy-app` |
| `pluginhook post-deploy` | `vhost-app` (see below) |
| `pluginhook docker-args` | `run-app-docker-opts` |
| `pluginhook install` | *install is not a hook* |

### build-app-tar and build-app-dir

App source receiving modules will use one of build-app-tar or build-app-dir depending on which better suits the mechanism by which they unpack their received source. For git-apps, if the Git repo does not use submodules and the `BUILD_KEEP_GIT_DIR` variable is not set), the commit will be passed to build-app-tar from `git archive`: otherwise, it will be cloned, and the directory it is cloned to will be passed to build-app-dir.

### `post-deploy` and `vhost-app`

Dokku uses `post-deploy` as the hook to configure virtual hosting for Nginx. In Plushu, this behavior has its own `vhost-app` hook. Behaviors that *should* come after the deployment of an app can be performed by using a numbered `deploy-app` hook.