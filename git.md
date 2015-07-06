# Git

## What is git?

_Git_ is a [version control system](https://en.wikipedia.org/wiki/Revision_control). Using _git_ allows to keep track of the changes in your project. This can be useful for several reasons, for example to compare with earlier versions.

More specifically, _git_ is a [distributed version control system](https://en.wikipedia.org/wiki/Distributed_revision_control). This means that, rather than a centralized server keeping a copy of the entire project's history, with clients only having the latest version, everyone keeps a full copy of the entire project's history. Technically, all copies are equivalent. However, by convention, one copy gets assigned the role of "master" copy. For the current project, the master copy is the one on github.

## Obtaining a copy of the project

You can copy the 'kul-systeemtheorie' repository to your own machine with the following shell command:

`git clone https://github.com/claesenm/kul-systeemtheorie.wiki.git`

(NOTE: If you have information on how to do this using the git gui, please add it.)

## Most important commands

The following are the most important commands you will use:

* Registering files:<br/>
  If you have created a new file that should be tracked by _git_, or you have changed a file that _git_ is already tracking, you should register it with the following command:<br/>
  `git add <file>`

* Obtaining the status of your repository:<br/>
  The following will show a list of files that have been changed, but have not yet been registered, as well as a list of files that have been changed, and have already been registered:<br/>
  `git status`

* Committing a version to the repository:<br/>
  By "registering" files (using the `add` command), you only enter them in the "working copy" of the repository. To really create a new version, you use the following command:<br/>
  `git commit`

* Copying your changes to the `github` master repository:<br/>
  You can save your changes to the master repository with the following command:<br/>
  `git push master origin`