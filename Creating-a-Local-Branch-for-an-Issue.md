# Creating a Local Branch for an Issue
The first thing a team member should do when tackling an issue is to create a local branch which will contain all the changes required to solve it. Eventually, after being reasonably confident that the issue is resolved, the branch will be pushed to the remote so that it can be pulled to the beamline machine for testing. Once testing is sufficiently performed, the branch will be merged back into that team members particular master branch.

## How to create a local branch for an issue
* First, select an issue to be solved
* Navigate to the Acquaman development folder: 
`cd beamline/programming/acquaman`
* Endure that you are on the current master branch for your development:
`git branch`
* If you are not on the correct branch, then switch branches:
`git checkout branchname` where branchname is the master branch from which you wish to fork.
* Create a new local branch for your particular issue:
`git checkout -b Issue###` where Issue### is the name of the issue you wish to work on.
* Endure that you have been moved to the new branch you've created:
`git branch`

You will now be able to make changes to the local branch, without altering any other code in any other branches.

## Note
If you wish to switch from one branch to another, endure that all your changes are committed before switching.