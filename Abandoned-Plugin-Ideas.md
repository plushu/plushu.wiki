## plushu-example-plugin

This was meant to be an example plugin that would use every capability of plugins available, used for testing the fledgling `plugins` install and update system, as well as providing a template to start writing new plugins from.

It was abandoned because its purpose ended up being superseded by the writing of *real* plugins for Plusku: testing the integrated ecosystem in action provides a better test of "every feature an app can have" than a contrived standalone plugin, and reading / copying code from *actual* plugins for Plushu (complimented by the [Style Guide][]) yields a better example of how plugins should be written than any meaningless "sample" ever could.

[Style Guide]: https://github.com/plushu/bash-style-guide

## plushu-startup

This was going to be a plugin that would install itself as a service to run at startup, then call startup hooks in other plugins.

It was abandoned because, in the rare case that a plugin does need to perform actions at system startup, it usually has further requirements (such as a dependency) that would be better handled by its own specific systemd or Upstart unit.

## plushu-backup

This was a planned plugin [for feature parity with Dokku](https://trello.com/c/4A0SRvxx/13-backup). However, Dokku's backup plugin never really made sense (it backs up configs but not the code base?) - there are many different ways users could expect "backup" to work (sending a tarball of /home/plushu to Tarsnap/Glacier, replicating addon content to replica nodes, etc), and no one approach lends itself more to a "backup" plugin than another.

## plushu-dokku-plugins-plugin and dokku-plushu-plugins-plugin

These were going to be plugins that would attempt to provide cross-compatibility between plugins for Plushu and plugins for Dokku ("plushu-dokku-plugins-plugin" being the plugin to emulate Dokku in Plushu, and "dokku-plushu-plugins-plugin" being the plugin to emulate Plushu in Dokku).

They were abandoned because (on top of the egregiously silly names) the difficulty in creating an adequate translation layer, between the way Plushu handles hooks, apps, and Nginx configuration, and the way Dokku does it, would outweigh the difficulty of natively porting every known Dokku plugin to Plushu (or vice versa) by hand.

For insight into doing what these plugins would have done, see [[Differences from Dokku]].
