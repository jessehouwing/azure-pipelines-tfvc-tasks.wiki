The **TFVC - do not sync sources** task prevents the agent from automatically syncing sources for the job. Use it when the job does not need the repository contents, for example when it works only with previously published artifacts.

### Configuration

Add **TFVC - do not sync sources** to the agent job in the classic pipeline editor. The task has no configuration inputs. It runs before the job and sets `Build.SyncSources` to `false` before the automatic source sync.

### Notes

* The task skips the automatic sync; it does not delete files already on the agent or prevent a later manual sync.
* Other TFVC tasks that operate on a workspace require an appropriate workspace and files to be available.
* The task is available in versions 2 and 3 of the extension.
