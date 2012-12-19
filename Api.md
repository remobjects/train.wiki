All scripts have an environment called "env", environments are linked to the parent environment. When setting something on env it's stored on the current envirnment. Reading first checks the current one, then the parent ones until it finds one (or returns undefined). Each script has it's own work directory, stored in the global "wd" property. All file operations are relative to the work directory, when a path starts with "~/" it's resolved to the user home dir. On Windows / is replaced with \ when used. All arguments are automatically expanded, it turns $(Test) into the local or environment value _Test_, if 'Test' is not available in the scope and environment it leaves it as-is, use $$ when you want $.

# Global members
* **wd** - Work directory
* **env** - Environment
* **sleep(msec)** - sleep for a given number of msec.
* **export(key, value)** - Sets an environment in the "root" environment so it persists in the parent script environment.
* **ignoreErrors(function() { .. })** - Run the code in the passed function but catch and ignore any errors that happen.
* **retry(c, function() { .. })** - Run the code in the passed function c times until it fails.
* **async(function() { .. })** - Run code async in another thread; Returns a task that can be waited for
* **run(scriptFN)** - Run a script (blocking)
* **runAsync(scriptFN)** - Runs a script asynchronously; returns a task that can be waited for
* **waitFor(tasksArray, timeout)** - Timeout is optional (infinite by default); raises any exception that was thrown in the async ones.
* **expand(value)** - Expands $name or $(name) to the js variable; $$ becomes $.

# logging functions
* **log(messageFMT, Data...)** - If the "Data..." arguments are missing, the message will be emitted as-is, else they'll use .net "String.Format" style formatting. Logs as a message.
* **log.error(messageFMT, Data...)** - If the "Data..." arguments are missing, the message will be emitted as-is, else they'll use .net "String.Format" style formatting. Logs as an error.
* **log.warning(messageFMT, Data...)** - If the "Data..." arguments are missing, the message will be emitted as-is, else they'll use .net "String.Format" style formatting. Logs as a warning.
* **log.debug(messageFMT, Data...)** - If the "Data..." arguments are missing, the message will be emitted as-is, else they'll use .net "String.Format" style formatting. Logs as a debug message.
* **log.message(messageFMT, Data...)** - If the "Data..." arguments are missing, the message will be emitted as-is, else they'll use .net "String.Format" style formatting. Logs as a message.
* **log.hint(messageFMT, Data...)** - If the "Data..." arguments are missing, the message will be emitted as-is, else they'll use .net "String.Format" style formatting. Logs as a hint.
* **error(messageFMT, Data...)** - same as log.error, but throws it.

# file functions
* file.copy(sourceFileMask, destFileOrFolder)
* file.move(sourceFileMask, destFileOrFolder)
* file.list(pathandmask, recurse): array of string
* file.remove(filename)
* file.read(filename): string
* file.write(filename, data)
* file.append(filename, data)
* file.exists(filename): bool
* ---------------------------------
* folder.list(pathandmask, recurse): array of string
* folder.exists(filename):bool
* folder.create(foldername)
* folder.move(sourcePath, destPath)
* folder.remove(foldername, recurse)
* ---------------------------------
* path.combine(a,b,c,d,...) 
* path.directorySeparator
* path.resolve(relative path, optional base): path
* path.getFileName(path): string
* path.getFileNameWithoutExtension(path): string
* path.getFileNameExtension(path): string
* path.getFolderName(path): string

# http
* http.getUrl(url)
* http.downloadUrl(url, targetpath): string

# zip
* zip.compress(zip, inputFN, fileMask, recurse, aPassword)
<pre><code>zip.compress("c:/output/my.zip", "c:/input", "file1.ext;file2.ext", false);</code></pre>
<pre><code>zip.compress("c:/output/my.zip", "c:/input", "file1.ext;file2.ext", false, "my pass");</code></pre>
* zip.list(zip): array of zipEntryData { name, size, compressedSize }
* zip.extractFile(zip, aDestPath, entry)
* zip.extractFiles(zip, aDestPath, entriesArray, aFlatten = false)

# Delphi/MSBuild
* delphi.getBasePath(delphi) ** returns the path where Delphi is installed.
* delphi.build(project, options)
* * delphi: string;
* * platform: string;
* * aliases: string;
* * conditionalDefines: array of string;
* * destinationFolder: string;
* * dcuDestinationFolder: string;
* * includeSearchPath: string;
* * unitSearchPath:string;
* * namespaces: string
* * otherParameters: string;
* * updateIcon: string
* * updateVersionInfo: {
* * * codePage: UInt16;
* * * resLang: UInt16;
* * * isDll: Boolean;
* * * version: String;
* * * fileVersion: String;
* * * company: String;
* * * description: String;
* * * legalCopyright: String;
* * * legalTrademarks: String;
* * * productName: String;
* * * title: String;
* * * extraFields: EcmaScriptObject;
* }
* msbuild.build/clean/rebuild/custom(project, options) // Custom doesn't pass any target 
* * configuration: string
* * platform: string
* * destinationFolder: string
* * extraArgs: string
* * toolsVersion: string  << accepted values "2","2.0","3.5","4","4.0"
* }
* msbuild.updateAssemblyVersion(files, assemblyVersion, fileversion) << fileVersion defaults to assemblyversion unless given.
<pre><code>msbuild.updateAssemblyVersion("AssemblyInfo.cs", MyVersion);
msbuild.updateAssemblyVersion("AssemblyInfo.pas", MyVersion);</code></pre>
* inno.build(script, optinos)
* * destinationFolder
* * extraArgs
* * defines: array of string

# gac (Windows only for now)
* gac.install(fn)
* gac.uninstall(name)
* gac.list("contains filter"): array of string

# Shell
* shell.cd("rel or absolute path") << change the work directory. cd(env["scriptpath"]) gets you back
* shell.cd("rel or absolute path", function() { .... }); change the path; run function and return to the original path.
* shell.exec(path, args, options) 
* * environment: object -- override the local environment
* * timeout: Integer -- seconds
* * workdir: String -- Work dir (null = none)
* * capture: boolean or function -- if true returns the output as a string; if a function it gets called for any output from the app.
* shell.execAsync(path, args, options): task -- same as exec; returns task; no capture support
* shell.system(command, workDir): string -- execute through cmdspec/shell
* shell.kill(task) -- Kill a process task.

# Mail
* mail.send(from, to, subject, body, options)
* * bcc
* * cc
* * attachments: array of 
* * * name
* * * data or filename

# SSH
* ssh.execute(host, command, user, password) -- password optional; If no password is passed one of the keys loaded through loadKey will be used.
* ssh.loadKey(fn, password) -- load an openssh key
* sftp.connect(host, path, username, password): sftp coonnection
* * .close -- close the connection
* * .listFiles(path): array of string -- list all files in the given path.
* * .listFolders(path): array of string -- list all folders in the given path.
* * .download(remote, local)
* * .upload(local, remote)

# Images
* images.createISO(iso, base, mask, diskname, recursive) -- creates a new iso

# Xml
* xml.fromFile(fn):xml -- load xml from file
* xml.fromString(data):xml -- load xml from string
* * .toFile(fn) -- save to file
* * .toString(): string - save to string
* * .xpath(query): xml -- run xpath query
* * value -- returns the string value

# Ini
* ini.fromFile(fn) : ini
* ini.fromString(val) : ini
* new ini(): ini
* * .toFile(fn)
* * .toString()
* * .getValue(sec, key, default): string
* * .setValue(sec, key, value)
* * .deleteSection(sec)
* * .deleteValue(sec, key)
* * .keysInSection(sec)
* * .sections(): array of string
