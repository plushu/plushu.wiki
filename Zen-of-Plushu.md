## It's easier to construct than to pick apart

If you could be provided with a string that can be parsed to determine three things, or the three things that could be used to construct that string, Plushu will provide the three things.

## Everything possible should be swappable

Never explicitly call out to another plugin. Use hooks, so other plugins can be swapped in to provide the relevant functionality.

## Code should require as little tweaking as possible, but no less

The rules in the [[Style Guide]] are chosen to avoid having to change additional code just to avoid side-effects in the event of a refactor.

## Directories are for sharing, files are not

If definitions can be spread across several files (eg. Nginx configuration), Plushu will put them into multiple files that can be moved and removed, rather than having multiple plugins try to futz with a single file.