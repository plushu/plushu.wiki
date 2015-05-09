These are some questions I can imagine people asking in the course of hacking on Plushu and/or making plugins for it:

## Why is there a `PLUSHU_DIR` variable *and* a `PLUSHU_ROOT` variable for `/home/plushu`? Which should I use?

See [issue 37](https://github.com/plushu/plushu/issues/37), where `PLUSHU_DIR` was created. Originally, everything was expected to go in subdirectories of `PLUSHU_ROOT`: however, it became apparent when looking at some alternative plugin structures and installation that this base may need to change for non-core assets.

This is being revisited in [issue 65](https://github.com/plushu/plushu/issues/65).