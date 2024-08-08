When a webstrate is created it only exists in the disk storage of the browser. To share a webstrate, it can be federated to one or more sync servers. MyWebstrates is compatible with the [Automerge Repo sync server](https://github.com/automerge/automerge-repo-sync-server).

If a webstrate is federated over a sync server, it can be downloaded to your local browser by appending `@my.sync-server.com` to the URL, e.g., `https://my.webstrates.net/s/4x2DVDDsMT12YfRmNP9njQ4eLvJ@sync.webstrates.net`. If you are sharing with someone who might not already have loaded the client, you can add a `?` in front of the `s`: `https://my.webstrates.net/?s/4x2DVDDsMT12YfRmNP9njQ4eLvJ@sync.webstrates.net` then it will route over the frontpage to install the MyWebstrates client.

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