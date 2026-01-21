The branching strategy this project uses is simple. 
We use three types of branches feature branches, release branches and the master branch.

#### Main
While it does trigger testing on pull requests our master branch is not meant to be completely stable.
We try to merge often to the master branch in order to avoid merge conflicts.

#### Release branches
Release branches should have completely stable, ready for release code.
They should be name in the form of `release/version.major`.
Merges to release branches trigger our CD pipeline and push an image to docker hub.  
If you make changes to a release branch in preparation for a new release merge the feature branch back into main so we don't lose any changes.

#### Feature branches
Feature branches are our most unstable branches. These are the branches where most of our commits are made -- they're basically the wild west.
Try to merge feature branches -- whenever in a presentable state -- into master often. 