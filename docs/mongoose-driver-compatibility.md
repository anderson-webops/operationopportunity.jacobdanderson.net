# Mongoose driver compatibility

The workspace and standalone backend lockfiles must both select
[MongoDB 7.9.1](https://github.com/mongodb/node-mongodb-native/releases/tag/v7.9.1).
Mongoose 9.13.1 declares `~7.9`, which admits the backend's pinned driver
without an override. The registry driver and the cursor cancellation patch
each retain their exact integrity checks.

Node 26.13.1 with synthetic MongoDB 9.0.8 verified ordinary Mongoose
connection, index, model, session, cursor, aggregation and reconnect behavior
with Mongoose 9.13.1 and the patched driver. The isolation fixture matched
the package integrities in both application lockfiles and passed the cursor
patch regression. Before release, require both clean installs and audits
and the site's isolated runtime acceptance.
