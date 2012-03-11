All scripts have an environment called "env", environments are linked to the parent environment. When setting something on env it's stored on the current envirnment. Reading first checks the current one, then the parent ones until it finds one (or returns undefined). Each script has it's own work directory, stored in the global "wd" property. All file operations are relative to the work directory.

# Global members
* **wd** - Work directory
* **env** - Environment
* **export(key, value)** - Sets an environment in the "root" environment so it persists in the parent script environment.
* **ignoreErrors(function() { .. })** - Run the code in the passed function but catch and ignore any errors that happen.
* **retry(c, function() { .. })** - Run the code in the passed function c times until it fails.

