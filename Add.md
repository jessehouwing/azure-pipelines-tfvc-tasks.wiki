Unlike edits and deletes, additions aren't automatically checked in, they need to be signaled before they'll be picked up by the Check-in task. Adding them is simple, just specify the paths you want included and they'll be added to the list.

### Configuration
* **Files to add** - specify one or more paths, separated by `;` or newline. While wildcards (`?`, `*`) are supported, they're not the same as the minimatch patterns used by other build task and do **not** support the recursive wildcard `**`.<br/><br/>Example: `$/MyTeamproject/Main/AssemblyInfo.cs`<br/><br/>
* **Recursion** - controls whether you'll be adding just the current folder/file (None), one level below the selected path (One Level) or all levels below the selected path (Full).
* **Apply Localitem Exclusions** - will ignore files that are specified in your `.tfignore` file if your repository has one.