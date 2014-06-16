After a given issue has been sufficiently tested, it will be necessary then to merge it back into the master branch from which it was originally forked.

## Performing a Merge
* Navigate into the Acquaman development folder: `cd beamline/programming/acquaman`
* Ensure all changes in the branch are committed: `git status`
* Return to the correct master branch from which the issue was originally forked: `git checkout parent` where parent is the name of the branch from which the issue was originally forked.
* Merge the tested branch back into its parent: `git merge Issue###` where Issue### is the name of the branch which you wish to merge back into its parent.

