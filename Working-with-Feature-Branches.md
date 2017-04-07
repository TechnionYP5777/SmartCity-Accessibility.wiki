# What are feature branches?

Working with git is possible with many different workflows.  So far we used one of the most basic workflow where everyone works on the same code, and everything is merged together with pulls and pushes.
Few of the problems that arise from this workflow are :

- Working on the same files by multiple people working on different features requires a lot of merges that don't achieve much.
- The master branch is the only branch, and often has broken code which makes the entire project unstable.

One of the more popular solutions for this problem is the Feature Branch workflow.
With the feature branch workflow the master branch only contains working code.  When adding new features we create separate branches for each feature, and work on the feature in their own branch.
Once a feature is ready (and passing their tests) the branch can be merged into the master branch.  These merges are more complicated as they contain more diverged code, but are done a lot less frequently.

# How to create a feature branch?

A new branch can be created using `git checkout -b my-feature master`, it created a branch called `my-feature` if such a branch doesn't exist.

The first push should be done using `git push -u origin my-feature` which will push it to the same branch on the origin remote repository.  Afterwards pushes can be done with the usual `git push`, which will push to the `my-feature` branch.

Finally, after work on the branch is done, the branch can be merged back into the master branch using 
```
git checkout master
git pull
git pull origin my-feature
git push
```
Another thing you might want to do is get the code from master branch (or any other branch) and put it into a feature branch (for example after you finished some work on a feature and merged it into the master, and you want to bring the feature branch up to date before continuing work on it).  This can be achieved using :
```
git checkout my-feature
git rebase master
```
# Working with Jenkins

The following methodology will be our way of working with Jenkins, it is not necessarily the only way.
For each branch on github we will have a separate project in Jenkins.  Each such project will be run automatically upon push to the branch he is responsible for.
Each such project will be configured to run the tests that are relevant to said branch.  This can be achieved using test categories - all tests for the feature can be marked under some category, which can be removed before merging to the master branch.