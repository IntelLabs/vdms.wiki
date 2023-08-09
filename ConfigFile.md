## VDMS Configuration File

VDMS uses a configuration file (written in JSON) that can be specified when starting the server by using the -cfg flag:

    ./vdms -cfg config-vdms.json

If no configuration file is specified, VDMS will try to open the default file (config-vdms.json), and will fail to initiate if the file is not found.

## Parameters

All the parameters in the configuration file are optional, as VDMS has default values for all of them.

| Param | Explanation | Default |
| ----- | ----------- | ------- |
| port | TCP port for incoming connections| 55555 |
| autoreplicate_interval | Time interval to backup the DB folder (Should be greater than 0) | -1 |
| unit | Unit of the `autoreplicate_interval` variable. Accepted values: `h` (hour), `m` (minute), or `s` (seconds) | s |
| max_simultaneous_clients | Number of max simultaneous connections open| 500 |
| db_root_path | Path to the root folder where all filed/objects will be stored | db |
| backup_flag | Boolean whether to use the auto-replication thread | false |
| backup_path | Path to store the backup DB | `db_root_path` |
| images_path | Path to folder where images (all formats) will be stored | images (db/images) |
| blobs_path | Path to folder where blobs will be stored | blobs (db/blobs) |
| descriptors_path | Path to folder where descriptors will be stored | descriptors (db/descriptors) |
| pmgd_num_allocators | Number of allocators when creating a new PMGD graph (this will only be used when creating a new graph, and ignored if the graph already exist) | 1 |
| storage_type | Database storage type. Accepted values: `local` (local storage), or `aws` (AWS S3) | local |
| bucket_name | Bucket name for AWS storage | vdms_bucket |


## Config File Example

```JSON
// VDMS Config File
// This is the run-time config file
// Sets database paths and other parameters
{
    "port": 55555,
    "autoreplicate_interval":-1, // it should be > 0
    "unit":"s",
    "max_simultaneous_clients": 100,
    // "backup_path":"backups_test", // set this if you want different path to store the back up file
    "db_root_path": "db",
    "backup_flag" : "false",
    "storage_type": "local", //local, aws, etc
    "bucket_name": "vdms_bucket",
    "more-info": "github.com/IntelLabs/vdms"
}
```


## Default Directories Structure

By default, VDMS will create a directory structure as follows:

```
db
├── blobs
├── descriptors
├── graph
│   ├── allocator.jdb
│   ├── edges.jdb
│   ├── graph.jdb
│   ├── indexmanager.jdb
│   ├── journal.jdb
│   ├── nodes.jdb
│   ├── stringtable.jdb
│   └── transaction.jdb
└── images
    ├── jpg
    ├── png
    └── tdb
```