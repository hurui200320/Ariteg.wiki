To use the ariteg core, we offered a simple CLI (command line interface).

Assuming the executable bin called `ariteg`, the command format is `ariteg <common option> operation <op option> [args]`.

## Common options

The common options is needed since all operations are going to use it, for example, the storage config.
The storage can be configured by env `ARITEG_CONNECT_STR`, which describes a storage backend. It works like JDBC.

For File storage, the format is `file:///path/to/ariteg-dir`, or `file://D:\path\to\ariteg-dir`. This is simple.

For Minio storage, the format is `minio://access@secret:host:port/bucketName`. The access key and secret key is contained in this string.

For encryption, the config env is `ARITEG_ENCRYPTION_KEY`. Try to input the same password every time since the program won't valid it, until the program fails to decrypt data with the given key. If you uploaded two files with two different keys, good luck when downloading them.

## Operations

There are operations you can do with the cli:

### ListEntry

`ls` command list all entries in the given storage, and print them on the console.

### RemoveEntry

`rm [ids]` command remove a list of entry in the given storage. It just delete the entry file, not the actual data. Just like `rm` in Linux, you can have multiple entry ids to delete.

### GarbageCollection

`gc` command delete all unreachable, aka not used nodes. This is useful when you `rm` some entries. This process might take a while since it will resolve all existing nodes and find out which node is not used by others.

### IntegrityCheck

`ic DEL_FALG` command performs a integrity check, that read all existing blobs and calculate the hash of the blobs. It will found all blobs that content failed to match the hash. If `DEL_FLAG` is true, the program will delete them, else, the program just leave them here.

### VerifyEntry

`verify [ids]` command will try to walk through the given entry/entries, to make sure they are readable. If the `[ids]` is empty, the program will verify all existing entries and might take forever.

### Upload

`upload [files]` command will upload the given file or folder one by one, each one will be their own entry.

### Download

`downlaod [id] [path]` command will download the whole entry (find by the `id`), and put them into the `path`.

### RunJavaScript

`run [path]` command will load the file and try to execute it as JavaScript. The js file might be a single file self-contained, since I don't know if nashorn will automatically resolve the import. And I don't write JavaScript, I don't know how to import other js files.


### Mount

`mount [path]` command will mount the content as a read-only FUSE in your system, where the `path` is the mounting path. In Windows, it must be something like `K:\\`, in Linux, you know what to do.

The mount command has some options:
+ `-u`, or `--uid`, set the owner uid of the mounted files.
+ `-g`, or `--gid`, set the owner gid of the mounted files.
+ `-d`, or `--dir`, set the permission for mounted directories. Note: the write permission will be masked because this is a read-only FS. Default is 755.
+ `-f`, or `--file`, set the permission for mounted files. The write permission will be masked. Default is 644

## Help

`ariteg help` is a useful command when you don't know what to do/how to use.

When the cli prompt text is not clear or make you confuse, open an issue.