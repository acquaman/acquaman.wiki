The Acquaman team uses GitHub for issue tracking, code review, and pull requests together with the ZenHub plugin to help with project management workflow and milestone management.  For the specifics of working on code with respect to an issue, checking out branches, etc. see [Git Workflow](https://github.com/acquaman/acquaman/wiki/Git-Workflow-with-Acquaman-Issues).  This section details how issues are organized with the various Labels from GitHub that we've setup with the extra pieces added by ZenHub (Estimates, Pipelines, Boards).

Issues and Pull Requests will be discussed separately, as they have slightly different workflow evolutions.  The goal of using these procedures is to be able to reliably track the progress of various milestones and attempting to be as accurate as possible when estimating new projects.  If the working correctly, we should be able to track the progress using ZenHub's Burndown charts (as seen below).

![Example Burndown Chart](https://dl.dropboxusercontent.com/s/k5k5mooqir6hv5c/Screen%20Shot%202015-08-28%20at%209.51.55%20AM.png?dl=0)

This way we can see how projects are going and be able to make smart decisions about whether to apply more or less  resources.  It also helps provide sanity checks on whether or not a project is too ambitious, starting to get scope creep, or if aspects of the project were mis-estimated.

--------------------

As a project management tool, ZenHub provides what they call _Boards_.  _Boards_ provide several _Pipelines_ that are used to organize issues allowing quick analysis of the state of various tasks.

Issues and pull requests are also assigned _Estimates_ as a way of showing how complex a task is expected to be.  Complexity is not a straight forward concept as it roughly maps to conceptual difficulty, implementation difficulty, and testability as a single aggregate number (an example of what an issue will look like in ZenHub is shown below).  For the purposes of this project we use the values _1, 2, 3, 5, 8, 13, 21, 40_.  It is important recognize that all issues that are assigned a _13, 21, and 40_ are not meant to be worked on as is and will be decomposed into smaller issues before being worked on.

![Issue in a board](https://dl.dropboxusercontent.com/s/482ikexhem3vm89/Screen%20Shot%202015-08-28%20at%202.12.07%20PM.png?dl=0)