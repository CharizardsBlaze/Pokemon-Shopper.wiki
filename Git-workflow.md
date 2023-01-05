## Feature Branches
High level overview: pull latest main, make a branch, commit changes, push to GitHub, make a PR, get it approved, merge it to main. Rinse and repeat.

Make issue corresponding to feature
`git checkout main`
`git pull to get main up to date`
`git checkout -b YOUR-NEW-BRANCH-NAME to switch to a new branch`

Make commits for a given feature.
Use semantic commit messages: type(scope): message e.g. feat(client): switch to React-Redux

Keep commits related to that feature branch. If you need to make other commits, go back to main, make a new branch, add those separate commits etc…

When you are done, `git push -u origin YOUR-NEW-BRANCH-NAME`

Navigate to GitHub
Select “open pull request”
Refer to any issues the PR will close, e.g. Closes #32, closes #46. You need to use “closes” for each issue separately.
Request a review

Address review comments by pushing more commits
When all checks pass, merge to main
On your local machine, `git checkout main`
`git pull`
Start the cycle again