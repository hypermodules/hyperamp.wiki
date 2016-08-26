This page is for brainstorming about the P2P library model.

- Albums/Media collections each get their own [hyperdrive](http://github.com/mafintosh/hyperdrive) archive.
- Libraries could be [hyperlogs](https://github.com/mafintosh/hyperlog) that handle CRUD conflicts via [hyperlog-index](https://github.com/substack/hyperlog-index).
- ~~Library metadata could be a running [hypercore](git@github.com:mafintosh/hypercore.git) registry that publishes device information and metadata between devices.~~  This prob won't work

These modules could get us to a fairly close to a working distributed library system.