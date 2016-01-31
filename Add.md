Unlike edits and deletes, additions aren't automatically checked in, they need to be signaled before they'll be picked up by the Check-in task. Adding them is simple, just specify the paths you want included and they'll be added to the list.

### Configuration
* **Files to add** - specify one or more paths, separated by `;` or newline. While wildcards (`?`, `*`) are supported, they're not the same as the minimatch patterns used by other build task and do **not** support the recursive wildcard `**`.<br/><br/>Example: `$/MyTeamproject/Main/AssemblyInfo.cs`<br/><br/>
* **Recursive** - controls whether you'll be checking in just the current folder/file (unechecked), or all levels below the selected path (checked).
* **Apply Localitem Exclusions** - will ignore files that are specified in your `.tfignore` file if your repository has one.