## Instance Persistence

Broccoli is persisting the instances you create. You can select the desired storage back-end depending on your needs. Currently, there are two storage back-ends supported: `fs` and `couchdb`.

You can select which one you like by setting `broccoli.instances.storage.type` to either `fs` or `couchdb`. Please keep in mind that both might need additional configuration.

### File System Storage `fs`

If you want to try Broccoli or run it as a single process for development purposes, you can start with the file system based storage. It requires you to specify a directory where it can store instances as JSON files through `broccoli.instances.storage.url`.

On startup, Broccoli will lock this folder (by creating a `.lock` file inside) because the file system back-end does not support concurrent access on these files. In case your Broccoli terminated irregularly you might need to check that you have no other Broccoli accessing this folder and delete the `.lock` file manually before restarting. Watch the logs if any data got corrupted or all instances could be loaded correctly. 

**Example Configuration**

```
broccoli.instances.storage.type=fs
broccoli.instances.storage.url=/instances
```

### CouchDB Storage

## Job and Service Status