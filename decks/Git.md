## The basics

Which command starts a new repository in the folder you're in?::`git init`

Which command copies a repository from a server?::`git clone`

Which command shows what has changed and what is staged?::`git status`

Which command puts a file's changes in the next commit?::`git add <file>`

Which command lets you stage only some of the changes in a file?::`git add -p`

Which command saves the staged changes as a commit?::`git commit`

Which command shows the history of commits?::`git log`

What are the three places a change can be?
?
- The working tree, where you edit
- The staging area, where the next commit is put together
- The repository, where commits are kept

## Looking at changes

Which command shows changes you haven't staged?::`git diff`

Which command shows the changes that are staged?::`git diff --staged`

Which command shows one commit and its changes?::`git show <commit>`

Which command shows who last changed each line of a file?::`git blame <file>`

## Branches

Which command makes a new branch and moves to it?::`git switch -c <name>` *the older way is git checkout -b*

Which command moves to a branch that's already there?::`git switch <name>`

Which command lists your local branches?::`git branch`

Which command brings another branch into the one you're on?::`git merge <branch>`

Which command puts your commits on top of another branch?::`git rebase <branch>`

Which command copies one commit to the branch you're on?::`git cherry-pick <commit>`

`HEAD` is the commit you have ==checked out==.

## Working with a server

What does `git fetch` do?::It downloads new commits, and doesn't change your files or your branches.

`git pull` is a ==fetch== followed by a ==merge== or a rebase.

Which command sends your commits to the server?::`git push`

Push a new branch called `decks` to `origin`, and track it.
?
```sh
git push -u origin decks
```

Why is `--force-with-lease` safer than `--force`?::It stops if the branch on the server has commits that you haven't fetched.

## Undoing things

Which command takes a file out of the staging area and keeps its changes?::`git restore --staged <file>`

Which command throws away the changes in a file that you haven't staged?::`git restore <file>` *you can't get them back*

Which command makes a new commit that undoes an older one?::`git revert <commit>`

Which command changes the last commit?::`git commit --amend`

Undo the last commit, and keep its changes staged.
?
```sh
git reset --soft HEAD~1
```

Which command puts your changes aside for later?::`git stash`

Which command brings back the changes you put aside?::`git stash pop`

Which command shows where `HEAD` has been, so you can find a lost commit?::`git reflog`

## Finding a bug

Which command searches the history for the commit that caused a bug?::`git bisect`

Start a search between a commit that worked, `v1.0`, and the one you're on, which doesn't.
?
```sh
git bisect start
git bisect bad
git bisect good v1.0
```
