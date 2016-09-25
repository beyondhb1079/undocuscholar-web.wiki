# Feature Branch Workflow
## The Short Version
Essentially, work from a separate branch, submit a pull request when finished, once approved and merged the website is updated with the changes.

1. `git checkout master`
2. `git pull`
3. `git checkout -b new_branch_for_fix_or_feature`
4. Do commits/rebase/merge on separate branch, keeping `master` up to date.
5. When your feature or fix is ready, `git push -u origin new_branch_for_fix_or_feature`
6. Go to GitHub and create a pull request so your code can be reviewed before merging into master.

## The Long Version
[Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)

## Reason For Flow
There are many reasons for using this workflow:

* To have other eyes double check the code changes.
* To get familiar with the code everyone commits.
* To ensure changes made to `master` are reviewed prior to being made, making it the stablest branch.
* To continuously deploy the website automatically whenever a pull request is approved and merged.
* To disallow pushing directly to the `master` branch.
* To allow anyone to contribute easily, whether via branches (team) or via forks (guest contributors).