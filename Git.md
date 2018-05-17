Here are some of the most common Git commands you may need.

---

### —Branching—
You should _**always work on a non-master branch**_. Additionally, if you're making significant changes to a particular section of the code, you should create a new, appropriately-titled branch for your work.

`git branch` —&ensp;Lists all the branches in your local git repo.

`git branch -a` —&ensp;Lists all branches in your local git repo **and** remotes.

`git checkout BranchName` —&ensp;Transitions to the specified (existing) branch.

`git checkout -b BranchName` —&ensp;Creates a new local branch, 'BranchName', and switches to it.

`git branch -d BranchName` —&ensp;Deletes a local branch.

`git remote prune RemoteName` —&ensp;Deletes local versions of remote branches that no longer exist. 'RemoteName' is usually 'origin' (see results of `git branch -a`).

---

### —Pulling—
You should _**always pull first**_.

`git pull origin master` —&ensp;

---

### —Merging—

---

### —Committing—
`git status` —&ensp;Displays all files modified since the last commit, and tells whether they are currently 'staged' for commit (will be included in the next commit), tracked (not staged, but git is paying attention to them), or untracked (new files that git doesn't know what to do with. You should `git add` them or stick them in the _.gitignore_).

`git log` —&ensp;

`git add -A` —&ensp;

`git commit -m ""` —&ensp;

`git reset` —&ensp;

---

### —Pushing—
`git push origin master` —&ensp;

---

### —Reverting—
`git reset --hard First7CharsOfCommit` —&ensp;

`git reset --hard HEAD` —&ensp;

`git clean -f` —&ensp;