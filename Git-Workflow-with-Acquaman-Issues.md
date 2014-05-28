This page details the workflow of an issue from creation, through testing, to completion. Sticking within this general workflow makes the management of issues and the tracking of changes as simple as possible.

## The life of an issue
In Acquaman, in general, issues should follow a general path:
* Problem/feature request is noted by a user of the system.
* An issue is added to github with as much information as is reasonable, detailing the issue. (see [Creating an Issue](https://github.com/acquaman/acquaman/wiki/Creating-an-Issue-in-github))
* The issue is claimed by a member of the Acquaman team on github.
* That team member creates a local branch with the name "Issue###", where ### is the number the issue is assigned by github (see [Creating a Local Branch for an Issue](https://github.com/acquaman/acquaman/wiki/Creating-a-Local-Branch-for-an-Issue))
* The team member makes changes within that branch, committing at logical intervals with a reasonably descriptive message. (see [Committing Changes to an Issue Branch ](https://github.com/acquaman/acquaman/wiki/Committing-Changes-to-an-Issue-Branch))
* Once the team member believes the issue to be fixed they mark the issue with the "Awaiting Testing" label in github
* When an opportunity arises to test the changes on the beamline, the team member pushes their issue branch onto the remote github repository. (see [Working With the Remote Acquaman GitHub Repository](https://github.com/acquaman/acquaman/wiki/Working-With-the-Remote-Acquaman-GitHub-Repository))
* The team member can then pull this issue from the remote github repository and test it on the beamline. (see [Working With the Remote Acquaman GitHub Repository](https://github.com/acquaman/acquaman/wiki/Working-With-the-Remote-Acquaman-GitHub-Repository))
* When confident that the changes have been sufficiently tested, the team member can merge these changes back into the master branch, and mark the issue as closed on github. (see [Merging A Tested Branch Back Into the Master](https://github.com/acquaman/acquaman/wiki/Merging-A-Tested-Branch-Back-Into-the-Master))
* When convinced that the branch is working as expected in production the local and remote branches for the issue can be deleted. (see [Cleaning Up Local and Remote Branches](https://github.com/acquaman/acquaman/wiki/Cleaning-Up-Local-and-Remote-Branches))