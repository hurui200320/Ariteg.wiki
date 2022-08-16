Read [Oracle Nashorn documents](https://docs.oracle.com/en/java/javase/14/nashorn/index.html) for more details about how you can invoke and interact Java in the JS code.

There are no bindings for js execution environment, all essential utils can be accessed as static members.

## Some useful classes

Here are some useful classes you might need when scripting.

The first one is [`CmdContext.kt`](https://github.com/hurui200320/Ariteg/blob/master/ariteg-cmd/src/main/kotlin/info/skyblond/ariteg/cmd/CmdContext.kt). When doing CLI executions, the storage backend, logger, and sub-command implementations are all in this class. This is a Kotlin object, and the member is `JvmStatic`, which means you can use it as a static class.

The second one is [`CmdUtils.kt`](https://github.com/hurui200320/Ariteg/blob/master/ariteg-cmd/src/main/kotlin/info/skyblond/ariteg/cmd/CmdUtils.kt), which offers a lot of handy functions for creating files and folders, deleting files and folders, creating new storage backends. They are `JvmStatic` too.

The last one is [`Operations.kt`](https://github.com/hurui200320/Ariteg/blob/master/ariteg-core/src/main/kotlin/info/skyblond/ariteg/Operations.kt), this is offered by ariteg core lib rather than the cmd lib. This object holds all raw operations which `CmdContext` used to implement functions. If you want more control, feel free to use this.

However, this is not the end of the story. Since you can access every class in the classpath, you can do more fancy things. I have already put some examples under [script folder](https://github.com/hurui200320/Ariteg/tree/v2022.08.16083628/ariteg-cmd/src/main/script), like filter and download, encrypt/decrypt repo. 

Happy scripting :)