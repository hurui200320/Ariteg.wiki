The JavaScript env is super simple. If you're familiar with Mozilla Rhino, then you might think the following content is excess. However, I don't familiar with that, and for this sake, I introduced the following global element.

## `context`

This is the all-in-one solution for simple scripting. It contains all functions the CLI uses. Like `download(id, targetFile)`, `gc()`. Refer to [CmdContext.kt](https://github.com/hurui200320/Ariteg/blob/master/ariteg-cmd/src/main/kotlin/info/skyblond/ariteg/cmd/CmdContext.kt) to see what you can invoke and what you need to invoke them.

## `logger`

If you need to print something in the console, you can use `logger`: `logger.info('something...')`.

## `utils`

If you need to upload or download, then you need files. Instead of calling `java.lang.something.something`, use `utils.createFile('path')` to create a File.

That's all for now. Yes, the utils only have one function.

## `operations`

This is the underlying implementation used by `CmdContext`. Normally you don't need this. But if you want to go deeper, you can refer to [Operations.kt](https://github.com/hurui200320/Ariteg/blob/master/ariteg-core/src/main/kotlin/info/skyblond/ariteg/Operations.kt). For `storage` and `sliceProvider`, you can find them at `context.storage` and `context.sliceProvider`.

Happy scripting :)