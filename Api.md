All scripts have an environment called "env", environments are linked to the parent environment. When setting something on env it's stored on the current envirnment. Reading first checks the current one, then the parent ones until it finds one (or returns undefined). Each script has it's own work directory, stored in the global "wd" property. All file operations are relative to the work directory.

# Global members
* **wd** - Work directory
* **env** - Environment
* **export(key, value)** - Sets an environment in the "root" environment so it persists in the parent script environment.
* **ignoreErrors(function() { .. })** - Run the code in the passed function but catch and ignore any errors that happen.
* **retry(c, function() { .. })** - Run the code in the passed function c times until it fails.

# logging functions
* **log(messageFMT, Data)** - Same as log.message.
* **log.error(messageFMT, Data)** - Place an error message in the log. Uses .NET style message format.
* **log.warning(messageFMT, Data)** - Place a warning message in the log. Uses .NET style message format.
* **log.debug(messageFMT, Data)** - Place a debug message in the log. Uses .NET style message format.
* **log.message(messageFMT, Data)** - Place a message in the log. Uses .NET style message format.
* **log.hint(messageFMT, Data)** - Place a hint message in the log. Uses .NET style message format.
* **error(messageFMT, Data)** - same as log.error.

# file functions
* file.copy(sourceFile, destFileOrFolder)
* file.list(pathandmask, recurse): array of string
* file.delete(filename)
* file.read(filename): string
* file.write(filename, data)
* file.append(filename, data)
* file.exists(filename): bool

* file.list(pathandmask, recurse): array of string
* file.exists(filename):bool
* file.create(foldername)
* file.delete(foldername, recurse)

* path.combine(a,b,c,d,...) 
* path.directorySeperator
* path.resolve(relative path, optional base): path
* path.getFilename(path): string
* path.getFilenameWithoutExtension(path): string
* path.getFilenameExtension(path): string
* path.getFoldername(path): string