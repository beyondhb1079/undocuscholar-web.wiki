The development workflow for UndocuScholar is based on the [Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows#feature-branch-workflow). The `master` branch is protected and can only be changed via pull requests.

## Flow Summary
1. Pick an [issue](https://github.com/beyondhb1079/undocuscholar-web/issues) and assign it to yourself
2. Create a branch locally off master for that issue with a reasonable name, such as `issue-12` or `broken-links-fix`
3. Make commits on the branch routinely and push your branch to the remote repo.
4. Routinely update your `master` to keep it up to date.
5. When ready, [`rebase` (or merge)](https://www.atlassian.com/git/tutorials/merging-vs-rebasing) on `master` to replay your work on top and have it ready to merge. You can read more about rebasing [here](https://git-scm.com/book/en/v2/Git-Branching-Rebasing).
6. Create a Pull Request to pull the changes in your feature branch into `master`.
7. Once approved by others, merge the pull request.