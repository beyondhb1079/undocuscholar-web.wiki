The development workflow for UndocuScholar is based on the [Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows#feature-branch-workflow). The `master` branch is protected and can only be changed via pull requests.

## Feature Branch Workflow Summary
1. Pick an [issue](https://github.com/beyondhb1079/undocuscholar-web/issues) and assign it to yourself
2. Create a branch locally (using the `git branch branchname` command) off master for that issue with a reasonable name, such as `issue-12` or `broken-links-fix`
3. `git commit` routinely and `git push` your branch to the remote repo so that you can work on it from wherever.
4. Routinely update your `master` branch with the command `git fetch master`.
5. When ready, [`git rebase master` (or `git merge master`)](https://www.atlassian.com/git/tutorials/merging-vs-rebasing) on `master` to replay your work on top and have it ready to merge. You can read more about rebasing [here](https://git-scm.com/book/en/v2/Git-Branching-Rebasing).
6. [Create a Pull Request](https://github.com/beyondhb1079/undocuscholar-web/compare) to request pulling in your changes in into `master`. Select your branch as the compare branch.
7. Once approved by others, merge the pull request and close the issue.

## Benefits of Feature Branch Workflow
* Other eyes double check the code changes.
* Allows others to get familiar with the code everyone commits.
* Ensures changes made to `master` are reviewed prior to being made, making it the stablest branch.
* Once merged in, changes are live on the website after automatic deployment succeeds..
* Disallows pushing directly to the `master` branch.
* Allows anyone to contribute easily, whether via branches (team) or via forks (guest contributors).