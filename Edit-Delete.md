The 2015 build engine uses local workspaces to download your sources to. The Edit and Delete operations you make to any file under the `$(Build.SourcesDirectory) that map to a TFVC workspace will automatically be detected by the [Check-in](Check-in) task.

There is no extra task or action required.