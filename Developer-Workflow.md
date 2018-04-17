# Overview
This article contains information necessary for developers working on this project. In particular, information about issue creation, issue assignment, time tracking, working with the repository, and other such topics will be documented in this article.

# Workflow
The following process is proposed in an attempt to minimize disruptions by having a clearly-defined process for working with issues, time tracking, and repository commits.

This proposed development process is broken down into several major activities:

* Issue reporting (bugs, enhancements, or tasks)
* Development
* Release process

## Issue Reporting
It is important to create issues in the tracker for task management and time reporting. The issue tracker is used to determine if an issue is currently being worked on or if it is part of the backlog.

* If an issue is being worked on, it has an assignee set. Before attempting to work on the issue, verify issue progress with the assignee to avoid duplication of work or conflicting edits.
* If no assignee is set, the issue is available. Before starting work, update the issue in Github and set the assignee to your account - this will tell others that the issue is now being worked on by you. 

To create an issue, perform the following steps:

1. In the Github project page, on the "Issues" tab, click on "New Issue"
2. Enter a title, which is a summary of the issue
3. On the right side of the form, select an "Assignee" (if known), "Label" (representing the issue type), and a "Milestone" (for when the issue must be completed by)
4. Enter any comments that may assist the person who works on resolving the issue
5. Click on "Submit New Issue"

## Development
Before starting, make sure that the issue is assigned to you. This will signal to the rest of the team that you're going to be working on the issue.

1. Update the issue to include time estimates by adding a comment including the estimated time to complete (10, 20, 30, 50, 80, 130, or 210 minutes) and minimum and maximum time estimates.
2. Verify that you are working on a branch from "develop" with your name. Merge any changes made to the "develop" branch into yours. When starting on any project modifications, you should be working only in your branch, and your branch should be at the commit point as "origin".
3. Perform development work as necessary, committing frequently. It is advisable to push your commits to "origin" at the same time. 

NOTE: Only commit files that you have modified, created, added, or deleted, and none other! Committing all changed files rather than only the ones you worked on will result in conflicts that require time and effort to resolve.

NOTE: Only commit source and asset files necessary to build the project. Do not place EXEs, shared libraries, or anything else that is a derived artifact of the build process. An initial ".gitignore" file was committed that should exclude most files/folders that are not necessary to share in the repository.

4. If you notice any merges to the "develop" branch that may affect your work, perform a merge from "develop" into your branch and resolve conflicts/fix problems as necessary. Doing this frequently greatly reduces the chances of causing conflicts or introducing bugs when your work is merged back into "develop" later.
5. When you have resolved the issue, merge your branch into develop and perform a quick check to make sure that the project is still buildable/playable. Once you are satisfied that the "develop" branch contains your updates and the project is working properly, close the issue in Github.
6. Add a comment to the issue that indicates how much actual time you spent working on the issue.

## Release Process
The release process assumes that the codebase in the "develop" branch is ready for release.

1. Merge the "develop" branch into the "master" branch
2. Tag the "master" branch with the release name/version
