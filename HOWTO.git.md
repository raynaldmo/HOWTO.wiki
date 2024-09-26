Table of Contents  
=================  
 
   * [Resources](#resources)  
      * [Tips](#tips)  
      * [Git Concepts](#git-concepts)  
         * [Git Repository (repo)](#git-repository-repo)  
            * [Git Object Store](#git-object-store)  
            * [Git Index](#git-index)  
            * [Git Commit Graph](#git-commit-graph)  
            * [Git Branches](#git-branches)  
            * [Configuration Files](#configuration-files)  
            * [Basic Configuration](#basic-configuration)  
            * [Aliases](#aliases)  
            * [Sample .gitconfig file](#sample-gitconfig-file)  
            * [Getting Help](#getting-help)  
            * [Cloning Repositories](#cloning-repositories)  
            * [Staging Changes](#staging-changes)  
            * [Status](#status)  
            * [Remove Un-tracked Files](#remove-un-tracked-files)  
            * [Diffs](#diffs)  
            * [Committing Changes](#committing-changes)  
            * [Viewing Commit History](#viewing-commit-history)  
            * [Blame](#blame)  
            * [Reflog](#reflog)  
            * [Show Commit Details](#show-commit-details)  
            * [Undoing Changes](#undoing-changes)  
            * [Move file or directory](#move-file-or-directory)  
            * [Remove file or directory](#remove-file-or-directory)  
            * [Altering Commits](#altering-commits)  
            * [Rewrite history of a entire branch](#rewrite-history-of-a-entire-branch)  
            * [Reverting Commits](#reverting-commits)  
            * [Cherry Picking Commits](#cherry-picking-commits)  
            * [Rebasing](#rebasing)  
            * [Resources](#resources-1)  
            * [Stashing Files](#stashing-files)  
            * [Remotes](#remotes)  
            * [Branching](#branching)  
            * [Merging](#merging)  
            * [Patch Workflow](#patch-workflow)  
            * [Tagging](#tagging)  
            * [Utility functions](#utility-functions)  
      * [Drupal Git](#drupal-git)  

# Resources
* [GitHub Git repo](https://github.com/git/git)  
* [Git Extras](https://github.com/tj/git-extras)  
* [giteveryday Manual Page](https://www.kernel.org/pub/software/scm/git/docs/giteveryday.html#PARTICIPANT)  
* [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)  
* [Add git branch name to bash prompt](https://coderwall.com/p/fasnya/add-git-branch-name-to-bash-prompt)  
* [Autocomplete Git Commands](http://code-worrier.com/blog/autocomplete-git/)  
* [GitHub training utils](https://github.com/github/training-utils)  
* [Learn Git](https://www.atlassian.com/git/tutorials/learn-git-with-bitbucket-cloud) 
* [Learn Git-Grep to Boost Your Command Line Search!](https://irian.to/blogs/learn-git-grep-to-boost-your-command-line-search/) 
* [Clean & Speed Up Your Local Git Repo With Three Commands ](https://dev.to/benvillalobos/clean-speed-up-your-local-git-repo-with-three-commands-5dnd)
* [Ways to improve git status performance](https://stackoverflow.com/questions/4994772/ways-to-improve-git-status-performance)
  * See section on UNTRACKED FILES AND PERFORMANCE (answer 5)
***

## Tips
* [Git refuses to reset/discard files](https://stackoverflow.com/questions/18536863/git-refuses-to-reset-discard-files)  
* [Git diff ignore whitespace](https://coderwall.com/p/crj69a/from-a-useless-git-diff-to-a-useful-one)  
* [Learn git-grep](https://irian.to/blogs/learn-git-grep-to-boost-your-command-line-search/)  
***

## Git Concepts
***

* Git is a version control system (VCS) built on top of an object store
  * A _VCS_ is software used for tracking changes made to files
* A Git project is represented by a “repository” (repo)
* Git repo contains the complete history of a Git project
  * History is a set of individual snapshots of project content—collections of files and directories—called "commits"

### Git Repository (repo)
* A Git repo is a database containing all the information needed to retain and manage the revisions and history of a project.
* Consists of two primary data structures
  * Object store
  * Index

#### Git Object Store
* Object store consists of four types of objects
  * Blob object
    * Holds file data
    * Each version of a file is separate _blob_
  * Tree object
    * Represents one level of directory information
    * Records blob identifiers, path names, and metadata for all the files in one directory
  * Commit object
    * Each commit points to a tree object 
      * Tree object basically points to file contents at time the commit was performed
    * Contains metadata for each change introduced into the repo
      * Meta data is author, committer, commit date, and log message
    * Contains SHA-1 hash of commit
    * Contains SHA-1 hash of parent commit
  * Tags
    * Assigns an arbitrary human readable name to a specific object - usually a commit

* Git object store is organized and implemented as a _**content-addressable storage system**_
* Each object in the object store has a unique name produced by applying _SHA-1_ to the contents of the object, yielding an SHA-1 hash value

_Diagram of Object Store Objects_

![Commit, blob, and tree objects](https://www.safaribooksonline.com/library/view/git-in-practice/9781617291975/01fig03_alt.jpg)

#### Git Index
* Git index is a "staging" area for commits
* Content source for commits

#### Git Commit Graph


#### Git Branches


#### Configuration Files
```bash
# /etc/gitconfig 
# contains values for every user on the system and all their repositories. 
# If you pass the option --system to git config, it reads and writes from 
# this file specifically.

# ~/.gitconfig or ~/.config/git/config
# Specific to user
# You can make Git read and write to this file specifically by 
# passing the --global option.

# .git/config of repository you're using - specific to that repository.

# Each level overrides values in the previous level, 
# so values in .git/config over-ride those in /etc/gitconfig
```

#### Basic Configuration
```bash
# use --global flag for it apply to all repositories
git config --global user.name "Test Tester"
git config --global user.email test@example.com
git config --global core.editor vim
git config --global color.ui auto

# omit --global flag for it to apply to specific repo
# cd repo-path
git config user.name test
git config user.email test@example.com

# check configuration settings
git config --list
git config -l
git config user.name
```

#### Aliases
```bash
# define alias
# global for all repos
git config --global alias.co checkout

# for local repo only
git config alias.co checkout

git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status
git config --global alias.unstage 'reset HEAD --'
git config --global alias.last 'log -1 HEAD'
git config --global alias.lol 'log --oneline'
git config --global alias.lola 'log --oneline --decorate --all'
git config --global alias.lolg 'log --graph --oneline --decorate --all'
git config --global alias.author 'log --pretty=format:"%h - %an, %ar : %s" --author'
git config --global alias.lf 'log --abbrev=10 --date=short --pretty=format:"%h %cd %an %s"'
git config --global alias.diffiw 'diff --ignore-space-at-eol -b -w --ignore-blank-lines'

# remove (unset) alias
git config --global --unset alias.last
git config --unset alias.last

# list all aliases
git config --get-regexp alias
```

#### Sample .gitconfig file
```bash
# .gitconfig
[filter "media"]
        clean = git-media-clean %f
        smudge = git-media-smudge %f
[user]
        name = test
        email = test@example.com
[core]
        editor = vim
[alias]
        co = checkout
        br = branch
        ci = commit
        st = status
        unstage = reset HEAD --
        last = log -1 HEAD
        lol = log --oneline
        lg = log --oneline --graph --decorate --all
[push]
        default = matching
```

#### Getting Help
```bash
git help config
git help add
git help commit
```

#### Cloning Repositories
```bash
# clone using URL
git clone https://github.com/abc/def.git
git clone https://github.com/jquery/jquery.git

# clone and checkout branch (one step)
git clone --branch 8.2.x https://git.drupal.org/project/drupal.git

# clone and checkout branch (two steps)
git clone https://git.drupal.org/project/drupal.git
git checkout --track origin/8.2.x 
# or more explicitly
git checkout -b 8.2.x --track origin/8.2.x

# clone using local path
# directory <dir1> contains valid git repo
# clone repo in <dir1> to <dir2>
git clone <dir1> <dir2>

# clone by copying
# directory <dir1> contains valid git repo
copy -R <dir1> <dir2>
```



#### Staging Changes
```bash
# staging changes - adding changes for tracking
# single file
git add <filename>

# stages ALL files, new, deleted, renamed, modified in current directory
git add .
git add . # recursively from current directory

# stages ALL files, new, deleted, renamed, modified
# -A flag is not required for Git version 2.x and above
git add -A
git add -A . # recursive

# stages all files except un-tracked files
git add -u
git add -u .  # recursive

# stage files and override .gitignore file
```

#### Status
```bash
# view status of working directory files and staging area (index) files
git status
git status -s
git status -sb

# show modified files
git ls-files -m 

# show tracked files
git ls-files

# show un-tracked files
git ls-files --others (or -o)
```

#### Remove Un-tracked Files
```bash
git clean -n # dry run
git clean -f

# remove un-tracked files and directories
git clean -f -d

# remove un-tracked files and directories specifying path
git clean -f -d <path>
git clean -f -d core/

# git status will not show empty directories
# to see and commit empty directory add file called .gitkeep to the directory
```

#### Diffs
```bash
# show diff of un-staged changes
# working directory versus index
# compares what's in working directory vs staging area (aka index)
# if all changed file have been staged, git diff will show no output
git diff

# ignore white space changes
git diff -b

# check for whitespace errors
# git diff --check

# show diff of staged changes
# index versus HEAD
# compares what's in staging area vs what's committed
# shows changes will go into next commit
git diff --staged
git diff --cached

# show diff of all staged and un-staged changes
# index versus HEAD
git diff HEAD

# show diff between working directory and specific commit
git diff SHA1

# show diff of specific file
git diff test.txt
git diff --staged test.txt

# show summary of changes instead of a full diff
git diff --stat
git diff --staged --stat

# only show file names
git diff --name-only

# diff between two arbitrary commits
# for better readability of diff output use older ref/SHA1 as first parameter  
git diff <older-ref> <newer-ref>
git diff <older-ref>..<newer-ref>

# diff between the last two commits:
git diff HEAD^ HEAD

# diff between two arbitrary commits of a specific file
git diff <older-ref> <newer-ref> -- file.php

# OR alternate syntax
git diff <older-ref>:file.php <newer-ref>:file.php
git diff HEAD^1:file.php HEAD:file.php

# after fetching from the remote repository see diff
# between your master branch and the remote master branch
git diff master origin/master

# after fetching from the remote repository see diff
# between your branch-a and the remote branch-a
git diff branch-a origin/branch-a

# shows file names only
git diff --name-only commit1..commit2

# diff between current workspace and a particular commit hash
git diff --name-only commit-hash

# diff files in branch-a
git diff branch-a:file1.txt branch-a:file2.txt
```

#### Committing Changes
```bash
# committing changes
# records a snapshot of the staging area
git commit 
git commit -v
git commit -m "Commit message"
git commit -a 
git commit -am "Commit message"

# commit specific file(s) that have been staged
git commit -am "Commit message" <file_or_directory>

# amending previous commit (not pushed yet)
git commit --amend
```

#### Viewing Commit History
```bash
# view all commits in reverse chronological order
git log
git log origin/master
git log <branch-name>

# view history starting from particular commit
git log <commit-hash>

# view commits that modify specific file
git log --follow  <file>  # all commits
git log -p --follow -n 1 <file> # last commit

# view range
# display last 4 commits
git log HEAD~4..HEAD
git log <older-hash> <newer-hash>

# show last two commits
git log -2

# show diffs of the last two commits
git log -p -2

# show diffs of three commits back and 2 commits back
git log -p HEAD~3..HEAD~2

# show abbreviated stats for each commit
git log --stat

# show each commit on a single line
git log --oneline
git log --oneline --graph --decorate

# options for more concise display
git log --pretty=short
git log --pretty=raw

# show commits in branch-a but not in branch-b
git log --oneline branch-a ^branch-b

# show commits in develop but not in master
git log --oneline master..develop --stat

# show commits in master but not in develop
git log --oneline develop..master --stat

# show commits by author
# string in quote marks is treated as a regexp
git log --author="test"
git log --author="tester"
git author 'ray'

# show commits by message
git log --grep="Issue 123"

# show summary of commits by author
git shortlog
git shortlog -n # order by number of commits

# show commits in branch <branch> not merged into master
git checkout <branch>
git cherry --verbose master
git cherry --verbose origin/master

# show raw log of all branches
tail -10 .git/logs/refs/heads/*
```
#### Blame
```bash
# show the commit, person, and date on which each line of index.php was changed
git blame --date=short index.php
```

#### Reflog
```bash
# shows chronological listing of ref (commit hash) history 
git reflog 
git reflog show
git log -g
git log --oneline -g

# show ref change history of branch-a
git reflog show branch-a
```

#### Show Commit Details
```bash
# show details of last commit
git show
git show HEAD
git show -s HEAD  # commit message only

# show details of 1 commit back from HEAD
git show HEAD~1

# show details using commit hash
git show <SHA-1>
git show <SHA-1> --name-only

# show commit message and summary of changes
git show --stat          # last commit
git show HEAD^2 --stat   # two commits ago

# show files in arbitrary hash
# hash can be from a different branch
git show SHA-1^{tree}

# show file content in branch-a
git show branch-a:file.txt

# show file content at hash
git show SHA-1:file.txt

# show SHA-1 hash of last commit in master branch
cat .git/refs/heads/master
```

#### Undoing Changes
* [Git Remove Last Commit – How to Undo a Commit in Git](https://www.freecodecamp.org/news/git-remove-last-commit-how-to-undo-a-commit-in-git/)
```bash
# revert a modified file
git checkout -- <file>

# revert a file to previous version
git checkout SHA1 -- <file>

# un-stage all files (remove from index)
git reset --mixed HEAD
git reset --mixed  # HEAD is assumed
git reset # --mixed and HEAD is assumed

# un-stage a staged file (removes file from index)
git reset HEAD <file>
git reset --mixed HEAD <file> 
git reset SHA1 <file>

# undo last commit
git reset --soft HEAD~

# un-stage all staged files and discard changes
# restore deleted contents of working directory
# assume some or all files were deleted by mistake (i.e rm -fr *)
# as long as .git directory is there and not compromised, deleted
# files can be recovered
git reset --hard
git reset --hard HEAD
```

#### Move file or directory
```bash
# use git mv
# moved file/dir automatically gets staged
git mv <file> <renamed-file>
git mv <dir1> <dir2>

# un-stage moved file/directory
git reset HEAD <file>
git reset HEAD <dir>

# Can also use unix mv command but will need to use git add to stage file(s)
mv <file> <renamed-file>
mv <dir1> <dir2>
```

#### Remove file or directory
```bash
# remove a file (or directory) from version control
# deletes the file/directory from working directory 
git rm <file>

# get the file/directory back
git checkout -- <file>

# commit the removal
git commit -m "Remove file from version control"

# remove a file (or directory) from version control
# keeps file/directory in working directory
# file/directory will then become "untracked"
git rm --cached <file>
git commit -m "Remove file from version control"
```

#### Altering Commits
```bash
# change the most recent commit
# can be used to update commit message and/or file changes
# will replace most recent commit with changes
git commit --amend

# change meta data (in this case author) 
git commit --amend --author "Bugs Bunny <bugsbunny@warnerbros.com>"

# use git reset command
# git reset changes your repository and working directory to a known state
# specifically, git reset adjusts the HEAD ref 
# to a given commit and, by default, updates the index to match that commit
# git reset can also modify your working directory to mirror the 
# revision of your project represented by the given commit

# restore working directory to match last commit
# wipes out all file modifications and newly added files
# git reset --hard
# git reset --hard HEAD

# undo last commit
# changes to files ARE preserved and files will be removed from index
git reset HEAD^
git reset --mixed HEAD^ # same as above (--mixed is assumed)

# undo last commit
# changes to files ARE preserved but files will stay in index
git reset --soft HEAD^

# undo last commit, removes staged and un-staged files
# this is a dangerous command as you can lose work!
git reset --hard HEAD^

# undo changes up to a particular commit
git reset SHA1         # files are preserved in working directory
git reset HEAD~3       # files are preserved in working directory
git reset --soft SHA1  # files are preserved in working directory
git reset --hard SHA1  # uncommitted files in working directory will be lost !
```

#### Rewrite history of a entire branch
* See [Git in Practice](https://www.safaribooksonline.com/library/view/git-in-practice/9781617291975/) Technique 47

```bash
# rewrite history of a entire branch
git filter-branch
```

#### Reverting Commits
```bash
# use git revert to reverse (undo) a given commit
# new commit will show in log and history is preserved

# revert last commit
git revert HEAD

# revert arbitrary commit
git revert SHA1
git revert master~2

# revert a range of commits
# revert last two commits
git revert HEAD^..HEAD

# recover deleted file
# find the last commit that affected the given path.
# As the file isn't in the HEAD commit, this commit must have deleted it.
git rev-list -n 1 HEAD -- <file_path>
git checkout <deleting_commit>^ -- <file_path>

```

#### Cherry Picking Commits
```bash
# git cherry-pick is typically used to introduce particular 
# commits from one branch within a repo onto a different branch
# cherry-pick is best used for individual commits that may be 
# out of sequence. 
# classic use case is back-porting bug fixes from a development
# branch to a stable branch
# example - cherry pick commit in feature/x branch into develop branch
git checkout develop
git cherry-pick feature/x    # feature/x HEAD
git cherry-pick SHA1         # SHA1 from feature/x branch

# cherry pick a range of commits
git cherry-pick SHA1-start SHA1-end

# cherry and change commit message be commit
git cherry-pick --edit SHA1

# If cherry-pick results in conflict do:
git cherry-pick --abort # abort cherry-pick

OR

# resolve conflict and
git add <file-that-had-conflict>
git cherry-pick --continue

```

#### Rebasing

```bash
# Rebasing Commits
# rebasing lets us move branches around by changing the commit that they are based on
# A common use for git rebase is to keep a series of commits 
# that you are developing up to date with respect to another branch

# Example 1
# bring feature/x branch up to date with master branch
# you always want to be in the branch you're making the change to
git checkout feature/x
git rebase master

# OR

git rebase master feature/x

# abort rebase with conflicts
git rebase --abort

# rebase with conflicts
# use git status to show files that have conflict
git status

# resolve conflict
...
git add <file_with_conflict>
git rebase --continue

# repeat above sequence until all commits have been cleanly applied

# reordering, editing, removing, squashing multiple commits into
# one, and splitting a commit into several are all easily performed by 
# git rebase -i

# interactive rebase of the most recent commit
git rebase -i HEAD^

# interactive rebase of the two most recent commits
git rebase -i HEAD~2

# Example 2
# Rebase after commit to <branch> from GUI (GitHub, GitLab or Bitbucket)
# Example branch is dev
git checkout dev
git fetch
git rebase origin/dev
```
#### Resources
[Git Questions – How and When do I Merge or Rebase?](https://blog.jetbrains.com/phpstorm/2017/07/git-questions-how-and-when-do-i-merge-or-rebase/?mkt_tok=eyJpIjoiWkRaallUbGpaalkyTWpNNSIsInQiOiJ5Wm9OclJqQjlnSHlVSjMwamRLZXNxNFo0OUdhVlRlQWM2STVaK3dnOG9QRm1sU3JKV1JPaFliWjdQbEw4elhjdXNkTWw3QlVEMVFlYkJ1bmhcL0x4dnJURUtBbnJTV0I1R011c2V6SG8xa2oybzFOXC95ZUVtNm9RVGkyVGNxY0o5In0%3D)  

#### Stashing Files
```bash
# stashing takes the current state of the working directory and index, 
# puts it on a stack for later, and gives you back a clean working directory.
# It leaves you at the state of the last commit.

# stash tracked files
git stash <optional comment>
git stash "WIP: stash changes"

# same as above command - save is default operation
git stash save <optional comment>

# stash tracked and untracked files
git stash -u
git stash save -u

# stash but don't touch index
git stash --keep-index


# view stashes
git stash list
git show-branch stash
git stash show
git stash show -p stash@{0}

# grab the most recent item from the stash list and 
# apply to current working directory
git stash apply

# grab the most recent item from the stash list
# apply to current working directory and drop the item
git stash pop

# above command is equivalent to
git stash apply
git stash drop

# grab a specific item from stash list
git stash apply stash@{0}  # most recent item
git stash apply stash@{1}  # next to most recent item

# remove item from stash list
git stash drop  # most recent item
git stash drop stash@{1} # next to most recent item

# remove all items from stash list
git stash clear
```

#### Remotes
```bash
# remote repositories are versions of projects that are 
# hosted somewhere on a network
# you can have several repos, each of which generally is 
# either read-only or read/write
# so that you don't have to use the full URL of a remote repo
# every time you want to synchronize with it, Git stores an alias or 
# nickname for each remote repository URL 
# use git remote command to manage remote repos

# HTTPS credentials caching
git config --global credential.helper 'cache --timeout 3600'

# list remote aliases
git remote -v

# show details of a remote
git remote show <remote-alias>
git remote show origin

# adding a remote
git remote add <remote-alias> <url>
git remote add origin https://example-repo.com
git remote add d8-devel https://github.com/test/d8-devel.com 

# setup remote tracking branches
git remote update
git remote update <remote-alias>

# rename a remote
git remote rename d8-devel d8dev

# remove a remote
git remote rm d8dev

# fetch (but don't merge) from a remote
git fetch <remote-alias>
git fetch origin
git fetch d8dev

# fetch (but don't merge) from all remotes
git fetch --all

# pull the latest code from the remote and merge
git pull <remote-alias> <branch>
git pull origin master

# pull and rebase
git pull --rebase origin master

# push data to a remote repository
git push <remote-alias> <branch>
git push origin master

# force push
git push -f origin <branch>
git push -f origin master

# the following does the same as above but with preferable syntax
git push origin +<branch>
git push origin +master

# push and set upstream remote tracking branch
# afterwards .git/config will have an entry like this:
# [branch "feature/123"]
#	remote = origin
#	merge = refs/heads/feature/123
# then to push to remote branch just do : git push
git push -u origin feature/123

# list references in a remote repository
git ls-remote <remote-alias>
git ls-remote origin

# see which commits are in master but not in origin/master
git log origin/master..master

# see which commits are in origin/master but not in master
git log master..origin/master

# create a new local branch and switch to it
git checkout new_branch
...
make changes, commit changes
.....
# push changes to remote repo
# this will create new_branch on remote repo
git push origin new_branch

# set up a local tracking branch from remote branch and switch to it
# remote branch is origin/develop

git checkout --track origin/develop
git checkout -t origin/develop
git checkout -b my_develop --track origin/develop

# set up a local tracking branch from remote branch but don't
# immediately switch to it
git branch develop --track origin/develop

# set up existing local tracking branch with remote
# assume local topic feature/123 branch already exists
# add new remote new-repo
git branch 
feature/123

git remote add new-repo <new-repo-url>
git branch --set-upstream feature/123 new-repo/feature/123

# un-track remote branch
git branch 
feature/123

git branch --unset-upstream feature/123

# delete remote branch test
git push origin :test
git push origin --delete test

# prune stale remote branches
git remote prune <remote-alias>
git remote prune origin
git remote prune --dry-run origin
```

#### Branching
```bash
# a branch in GIT is a reference to an arbitrary commit
# Creating a new branch is just a way to create a separate and 
# independent working directory, index (staging snapshot), and history
# list of branches
git branch
git branch -av
git branch -avv

# used --list switch for 'globbing'
git branch  --list '*e*'

# show SHA-1 hash of all branches
tail .git/refs/*/*

# show branches that have been merged into master
git checkout master
git branch --merged

# show branches that have not been merged into master
git branch --no-merged

# show branch details
git show-branch -a

# show commits in a branch
git show-branch branch-name
git show-branch --more=10 branch-name

# create new branch based on master branch
git checkout master
git branch branch-name

# create new branch-a based on branch-b
git branch branch-a branch-b

# create new branch-a based on commit hash
git branch branch-a SHA1

# make a branch the active branch
git checkout branch-name

# make a branch the active branch and merge modified
# files into the newly active branch
# merge is only done in working directory, no commit is
# made in the newly active branch
git checkout -m branch-name

# create a branch based on master branch and switch to new branch
git checkout master
git checkout -b branch-name

# create <branch-a> based on <branch-b> and switch to <branch-a>
git checkout -b branch-a branch-b

# rename a branch
git branch -m branch-current-name branch-new-name

# delete branch
git branch -d branch-name

# show files in different branch
git show <branch-name>{tree}
git show feature/a{tree}
```
#### Merging 
```bash
# A merge unifies two or more commit history branches. 
# Most often, a merge unites just two branches, although Git 
# supports a merge of three, four, or more branches at the same time

# workflow to merge branch-a changes into branch-b
git checkout branch-a

# make changes in branch-a
# ...
# ...
git checkout branch-b

# see what's being merged into branch-b
git log branch-b..branch-a --stat

# merge branch-a changes into branch-b
# you always want to be in the branch that you're merging changes into
git merge branch-a

# show un-merged files
git ls-files -u 

# resolve merge conflict(s)
# edit content in conflicting files
git add
git commit

# merge latest changes fetched from remote repo
# to the local repo branch
git checkout <branch>
git fetch
git merge <remote-alias>/<branch>

git checkout master
git branch
* master
git fetch
git merge origin/master
```

#### Patch Workflow
```bash
# do work in develop branch
git checkout -b develop
....
# create patch file
# create a diff for every commit in develop branch that's not
# in master branch
git format-patch master

# create patch based on arbitrary commit
git format-patch SHA1 -f <location> 

# patching with a diff file
git apply <diff-file>
# run from directory where .git directory is located
git apply --verbose --directory=<file_directory>

# can run with this way too ?
git apply < <diff-file>

# apply and merge patch
git am < patch_file.patch
```

#### Tagging
```bash
# tags are human readable labels for commit objects
# tags are static once made and always point to the same commit 
# there a two types of tags: simple and annotated

# simple tag
# use simple tag for 'bookmarking'
# if you tag a branch and then delete the branch you can get the branch back by doing
# git checkout -b <branch-name> tag
git tag "tag1"
git tag "tag2"
git tag "tag-"$(date +'%F-%H-%M')
git tag "tag2" <SHA-1 hash>

# tags are one line files under .git/refs/tags/ that contain the SHA-1 commit hash tag points to
# multiple tags can point to the same commit
ls .git/refs/tags/
tag1	tag2

cat .git/refs/tags/tag1
27a6d108b32dfc63e9fe83981e9b1a34a0e247c9

cat .git/refs/tags/tag2
27a6d108b32dfc63e9fe83981e9b1a34a0e247c9

# list tags
git tag -l
tag1
tag2

git tag --list Version*

# annotated tag
# annotated tag is a separate object type and not a commit object
# use annotated tags for code releases
git tag -a -m "Version 1.0" v1.0

# show information about a tag
git show -s <tag>
git show -s v1.0

# use cat-file to show tag information
git cat-file -t v1.0
commit

git cat-file -p v1.0
object 8e7a27939bf96054b85b28f809912be07269d69e
type commit
tag 1.0
tagger test <test@example.com> 1492989098 -0700

# push tag to remote
git push origin v1.0

# push all tags to remote
git push origin --tags

# delete tag from remote
git push origin --delete v1.0

# remove tag from local repo
git tag -d v1.0

# rename tag
git tag 1.2 1.1  # rename 1.1 to 1.2

# checkout branch based on tag
git checkout -b <branch> <tag>

# Get files by tag name
git checkout tags/<tag name>
git checkout tags/v1.0
```

#### Utility functions
```bash
# list references (SHA1 hashes)
git show-ref
37d92bf0cffd45d0fb1dc5ae40de2961ff80109e refs/heads/develop
c22e8338717933b59b79bacc4d66ba2e4354a394 refs/heads/feature-persons
486db1d1eedc5ffb96b7ca87228e827c48ca5356 refs/heads/master
486db1d1eedc5ffb96b7ca87228e827c48ca5356 refs/remotes/origin/HEAD
37d92bf0cffd45d0fb1dc5ae40de2961ff80109e refs/remotes/origin/develop
c22e8338717933b59b79bacc4d66ba2e4354a394 refs/remotes/origin/feature-persons
486db1d1eedc5ffb96b7ca87228e827c48ca5356 refs/remotes/origin/master
486db1d1eedc5ffb96b7ca87228e827c48ca5356 refs/tags/release-1.4

# show information about an object
git cat-file -t <ref>
git cat-file -p <ref>
git cat-file -t master
git cat-file -p develop
git cat-file -p <SHA-1 hash>

# show branches and their commits
git show-branch

# rewrite branches
# use to permanently remove unwanted commits from Git object store
git filter-branch

# consistency check of working dir and object store
git fsck
```

```bash
- Some terminologies:
    origin: the latest head of remote repository that you cloned your tree from

    master: your master local branch

    origin/master: when you "fetch", the delta goes into origin/master

    name^ : The parent of any commit is referenced using the caret symbol. If
            a commit has more than one parent, the first is used.

    name~n : A commit's nth ancestor may be referenced using a tilde (~) followed
             by the ordinal number.

    name:path : To reference a certain file within a commit's content tree, specify
                that file's name a&#57741;er a colon. &#57482;is is helpful with show, or to
                show the difference between two versions of a committed file:
                $ git diff HEAD^1:Makefile HEAD^2:Makefile

    name1..name2 : This and the following aliases indicate commit ranges, which are
                   supremely useful with commands like log for seeing what's happened
                   during a particular span of time.
                   The syntax to the le&#57741; refers to all the commits reachable from
                   name2 back to, but not including, name1. If either name1 or
                   name2 is omitted, HEAD is used in its place.

    name1...name2 : A "triple-dot" range is quite different from the two-dot version
                    above. For commands like log, it refers to all the commits referenced
                    by name1 or name2, but not by both. The result is then a
                    list of all the unique commits in both branches.
                    For commands like diff, the range expressed is between name2
                    and the common ancestor of name1 and name2. This differs
                    from the log case in that changes introduced by name1 are not shown.

```

