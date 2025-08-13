# Git-Cheatsheet

A personal cheatsheet for commonly used commands, as well as usueful things to keep in mind while using Git

## Git Commands


### Clone a remote repo:

`git clone <repo URL>`

For example:

`git clone https://github.com/Walle-the-admn/Git-Cheatsheet.git`


### Check the status of staged/unstaged files in Git

`git status`

### Set the user and email of the author of the file changes

`git config --add --global user.name <user name>`

`git config --add --global user.email <email@address.com>`

### Create a new repository on the local machine

`git init

## Git Basics

### The three states of files

Any file can be in one of several states according to git. Here are the three most common and basic ones:

- untracked > not being tracked by git

- staged > marked for inclusion in the next commit

- committed > saved to the repositories history

### Commits

Commits are unique, immutable SNAPSHOTS of a repo at a specific point in time. Each commit has a unique hash that differenitiates it from all other commits.


### Git Files

Refer to git config --help for more info

local > .git/config
global > ~/.gitconfig
system > /etc/


### Git vs. non-Git

The only difference between a repo/directory/file managed by git vs one that is not managed by git is the .git directory

