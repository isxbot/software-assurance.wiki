I've created user branches for each team member, so we can keep off the master branch and preserve it for finished products.

To use your branch:
* Clone the repository using `git clone https://github.com/isxbot/software-assurance.git`.
* List the branches using `git branch -a`.
* Checkout your branch using `git checkout <your branch name>`, for example `git checkout dillon`.
* Create files, make changes, etc, and do `git status`. This will show untracked files and changes made to existing files.
* Stage your changes using `git add <file1> <file2> <file3>` or to stage all changes, `git add -A`.
* Commit your changes using `git commit`.
* Describe the work you've done in the commit message, for example: "Added the list of security features to the proposal."
* Push the changes to your branch using `git push origin <your branch name>`, for example, `git push origin dillon`.
* Open a pull request by clicking _New pull request_ on the upper left of the page.
* Leave the base branch as master and compare your branch to it using the drop-down boxes.
* Add the other team members as reviewers from the reviewers section on the right side of the page.
* Leave a comment describing your work, and click _Create pull request_

Additionally, you can edit documents directly from Github. Switch to your branch using the drop-down box, edit or add documents, commit, and create a pull request using the GUI.

EDIT:

Be aware that you'll need to keep your local user branch up-to-date with the changes merged to master. To do this:
* `git checkout master` _Checkout the master branch locally._
* `git pull` _Pull the current state of master from the remote master._
* `git checkout <user branch>` _Checkout your user branch locally._
* `git merge master` _Merge the current state of master to your user branch._

This will update your user branch with the most recent changes from master.