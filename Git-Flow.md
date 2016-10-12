Guidelines for Github

* master is a protected branch
 * no commits are allowed to master
* every change should go through a pull request
* accepted pull request always squashed and merged(use the button on the ui)
 * git fetch
 * git rebase -i origin/master
  * change the "pick"s to "s" from the second from the top
* the final commit message is the name of the pull request
 * [MS-{Taiga ticket number}] {Commit message}
* the acceptance of PR
 * at least one approved code review by the team
 * green CI builds
 * optional: codacy, codecov, other reviews from team members

* code review process
 * use the start review feature instead of single comments


