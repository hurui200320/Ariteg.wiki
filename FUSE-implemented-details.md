In release [v2022.10.20052223](https://github.com/hurui200320/Ariteg/releases/tag/v2022.10.20052223), I implemented a read-only FUSE using jnr-fuse. Here I'll explain how I did that.

## FUSE in a nutshell

FUSE means `Filesystem in Userspace`, it's an important feature in the Linux kernel, which allow developers to introduce a custom-developed filesystem without messing around the kernel itself. It's a set of interfaces where the kernel will forward the fs accessing request to your userspace program, making the develop easier and simpler.

## JNR-FUSE

Lib [jnr-fuse](https://github.com/SerCeMan/jnr-fuse) is a great fuse lib to use in java. Although we have JNI-FUSE and [dokany](https://github.com/dokan-dev/dokany), I found out JNR-FUSE is fairly simple and easy to use, while all of them are not well-documented.

## Implement a read-only FUSE

A read-only FUSE is very simple, all you need is to implement the following methods:
+ `getattr`: Give info about the given path, like it is a dir or a file, how big it is, who the owner is, what the permission is, etc.
+ `readdir`: Give info about a give dir, aka, get the list of it's content.
+ `open`: Do something when opening a file. Normally you don't need this, but I implemented an index cache, and the file index will be warmed-up when opening the file.
+ `read`: Read the data out of the file.
+ `statfs`: Give info about the FUSE itself. Essentially, you don't need it. But it would be nice to see the total file size should in windows explorer.

For those implementations, I think it's fairly easy to understand the code, considering I wrote a lot of comments along with the code: [AritegFS](https://github.com/hurui200320/Ariteg/blob/master/ariteg-cmd/src/main/kotlin/info/skyblond/ariteg/cmd/fuse/AritegFS.kt)

## Caches and index

The main object to explain is caches and index. 

In the beginning, I didn't think about the filesystem. So the design lacks some limitations, like recording the size of each blob, limiting what character you can use in the name, and even the storage structure itself is not friendly to random reading.

### The size of blobs

In the beginning, there are no records for the size of each blob, because we don't need them for sequential reading. But for random access, if the request has a non-zero offset, without size info, we have to read each blob one by one (reading from the backend, decrypting it, verifying it) to just get the size and then let the GC recycle it. Also, when someone asks about the size of the file, we need to read the whole file and discard it. What a way to waste time and power! If we stick with the old structure, of course, we can index blobs' sizes and store them somewhere. However, it requires extra work to maintain sync with deleted blobs, either we change the code for deleting, or take care in the new code. 

I think that is a patch, not a fix. So I changed the underlying structure by adding `size` to `Link` (considering this is a pure CLI java program, shouldn't be widely used), making it a breaking change, aka, you need to download all existing content, save it somewhere, update the program, then re-upload all of them. But the benefit would be huge: Now we can get the blob size simply from the reference (aka the link). We can calculate the file size by just reading all the LIST objects, just a few megabytes!

### The naming constrain

Yeah, the name. In the MerkleDAG, we reference things using the hash. The name is for humans, the computer doesn't give a sh!t. However, you want a FUSE because you want to navigate through your data, in a human way. Thus, the folder and file names must be human-readable names, not hashes.

For entries, we find them by `EntryId`s like `1234-5678`. Each entry will be translated into names like `1234-5678 The name of the entry`. However, for its content, there is no such id. All we have is hash, which is super long for humans. But operating systems are picky: You can't use `\\`, `|`, `<`, and some other characters in a filename. If you upload your content from Linux and read it in Windows, you might have trouble displaying them in Windows explorer.

How to fix it? I just leave it there. There is no way to remap the names without 100% confidence that the new name won't collide with another name. So each time I found a potential illegal filename, I print a warning in the console. The user takes the risk.

### Random accessing the file

There is one last issue: Random accessing the file. In the first issue, I introduced the size and eliminated the need to read each blob. However, for a big file, we still need to read LIST objects, resulting in high read latency. To fix that, we flatten the file into a list of BLOB references. From `LIST[LIST[B1, B2], B3, LIST[B4, LIST[B5, B6]]]` to `[B1, B2, B3, B4, ...]`. This will limit how many blobs you can have in a single file. You can still store a file as an infinite number of blobs in sequential reading and writing, but for random reading, the max size of a list is 2147483647. If each blob is 512KB, you can ONLY store less than 1PB (1023.9999 TB) data in a single file. What a frustrating limit!

By flattening the file as a simple list, and storing that list in memory, we can quickly find the correct blob for the given offset, without waiting backend sending the LIST each time.

### But it's too slow!!!!

You might notice: `read` takes a string as the path, which means each time, we need to parse that string into a link. During that process, we might need to request some ENTRY and TREE objects, again and again, wasting time and bandwidth. How to fix that?

CACHING THEM ALL!

LOL