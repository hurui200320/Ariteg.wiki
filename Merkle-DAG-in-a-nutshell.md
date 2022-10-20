Just like IPFS, restic and other chunk level deduplication system, this program slice files into smaller chunks. Some chunks might have identical data, so we can keep only one copy of those chunks and call it duplication. To organize those chunks, we use hash and some tree-like structure. However, the deduplication breaks the tree: normally a node in a tree can only have 1 father node, but now with deduplication, a node can have multiple father node, so it becomes a DAG.

To make a DAG/tree into Merkle DAG/tree, all you need to do is using hash to index nodes. However, the hash part is not ideal in real world: Hash can collide. In this program, I use two different hash function and concatenate the result. More specifically, SHA3-512 and blake2b-512, using multihash base58 encode, concatenate with `,`. This will ensure the safety even SHA3-512 is collided on some chunks. But there is still a change when SHA3-512 and black2b-512 collided at the same time, and, if this happens to you, congratulations, you're the chosen one, LOL.

## Details

More specifically, we have 4 types of nodes. They are: blobs, lists, trees, and entries.

The blobs are the actual container of the chunk data. It's content is the data itself (maybe encrypted, but it just pure data, no header).

To index a blob, or any other nodes, we need a link. In this program, the link has following fields:
+ `hash`, the hash of the content, using SHA3-512 and blake2b-512 with multihash base58 encoding, concatenate with `,`. It's a string.
+ `type`, a enumeration, it can only be blob, list, or tree. No entry.
+ `size`, the actual size of the targeting obj.
+ `name`, this is optional, so it's a nullable string. It represent the item name in trees.

With this link, we can refer blobs or even other nodes in the DAG.

To represent a serial chunk of data, like `[chunk1, chunk2, chunk3]`, we have the list. The list is represented by a list of links. The order matters. And the name in the link would be ignored since individual chunks don't have meaning. With the list, you can represent a big file. The content of the list can be blobs and other lists so that you can have nested lists: `[chunk1, chunk2, [chunk3, chunk4], chunk5]`.

To represent something like a folder, we have the tree. The tree is similar to a list, it is just a list of links. However, the order does not matter (but changing the order will result in a different hash). The name matters. Each link in the tree is an item, it can be a blob (a small file stored into a single chunk), a list (a big file sliced into multiple chunks), and another tree (a subfolder in the current folder). The link's name is the file name or subfolder name. It can't be null, and the same name cannot show multiple times in the same tree node (How can you have multiple folders with the same name in the same folder? Windows/Linux won't be happy with that).

Now you can store files and folders into the Merkle DAG. But how to index them? Aka, how do I know what data is in the system? Meet the `Entry`. This is a special node that works like root node, but for a certain file/folder. There is no root node in the DAG. The entry will record the root hash of the blob/list/tree node, and some other useful info, like name, create time, note, etc.