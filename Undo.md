Unlike edits and deletes, additions aren't automatically checked in, they need to be signaled before they'll be picked up by the Check-in task. Adding them is simple, just specify the paths you want included and they'll be added to the list.

### Configuration
* **Files to undo** - specify one or more paths, separated by `;` or newline. While wildcards (`?`, `*`) are supported, they're not the same as the minimatch patterns used by other build task and do **not** support the recursive wildcard `**`.<br/><br/>Example: `$/MyTeamproject/Main/AssemblyInfo.cs`<br/><br/>
* **Recursion** - controls whether you'll be undoing just the current folder/file (None), one level below the selected path (One Level) or all levels below the selected path (Full).

### Advanced
* **Delete Adds** - Also deletes file added to the workspace