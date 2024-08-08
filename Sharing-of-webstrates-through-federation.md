When a webstrate is created it only exists in the disk storage of the browser. To share a webstrate, it can be federated to one or more sync servers. MyWebstrates is compatible with the [Automerge Repo sync server](https://github.com/automerge/automerge-repo-sync-server).

To federate a webstrate to a sync server call:
```
webstrate.addSyncServer('my.sync-server.com')
```

To remove a sync server call:
```
webstrate.removeSyncServer('my.sync-server.com')
```

To list a webstrate's sync servers:
```
webstrate.getSyncServers()
```

When a sync server is added to a webstrate the event `syncServerAdded` is triggered. When a sync server is removed `syncServerRemoved` is triggered.