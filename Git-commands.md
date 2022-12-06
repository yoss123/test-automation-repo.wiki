In order to validate that GIT is installed in our machine, we can run "git --version" command.

In order to run git commands on a repository, we first need to move to that repository directory in our local machine via a terminal. For example, /Users/yossidahan/src/{repository-name}

**Checkout to remote branch**
1. git fetch
2. git checkout {remote_branch_name}

**Adding aliases**
- cat ~/.gitconfig // To see what the file contains
- vim ~/.gitconfig // To edit the file
- Add the alias, for example, co=checkout, and save the changes ("i" -> esc -> ":wq"+enter)
```bush
[user]
	name = Yossi Dahan
	email = yossi.dahan@ownbackup.com
[alias]
 	co=checkout
```
- Test the alias by running it

**Cloning**
- git clone git@url/repository-name.git - clone the specified repository to current local directory
<br>

**Adding new file to repository**
- git add {file_name_to_add}
<br>

**Merging develop branch to my branch**
- git checkout develop
- git pull // Update the develop branch with recent changes
- git checkout {my branch name} // Moving to my branch
- git merge develop // Merging the updated develop branch to my branch
- git push -u -q// push the merged branch to the repository ; Triggers pipeline run
<br>

**stash**
- git stash ; recording aside all the local changes that I didn't commit (sometime those local changes prevent us from running 'git pull')
- git stash pop ; restoring all the recorded local changes from the 'git stash' command
<br>

**To add my code to develop branch:**
- git stash ; save aside files with changes
- git pull ; to get the latest changes
- git stash pop ; return the files that were saved aside with stash command
- git checkout -b feature/{branch-name} ; creating new branch and checking out into it. branch-name example: jns-4021-unitest-for-demo
- git add . ; adding **ALL** the changes to the branch created in the previous step
- git add sepcific-file-path-to-commit ; Adding a specific file to the branch that will be committed when we'll run the git commit command
- git commit -m "commit message" ; after running this the changes disappear from the commit window in PyCharm
- git push ; in case its the 1st push to the branch I'll be asked to run the next command: git push --set-upstream origin feature/{branch-name}
- Note 1: to undo the last commit changes execute the next command: git reset --soft HEAD~
- Note 2: After pushing my commit to the branch I created, I need to:
1. Open GitLab in the web browser -> click on 'Merge requests' on the left panel
2. on the top of the page there will be a notification on the push you made to the new branch created. Click on "Create merge request" button under it
3. On the opened window click on "Create merge request" button (not a must but you can also add reviewers names)
4. After 2 reviewers approved my CR I need to execute the merge: Click 'Approve' in the Merge request in GitLab and then 'Merge'
<br>

**Config my git**
- git config --global user.name "yossi" - config my user name at git to "yossi"
- git config --global user.email "myemail@google.com" - config my user email to "myemail@google.com"
<br>

**Misc**
- git status ; See What Branch You're On
- git branch ; See local branches
- git branch -r ; See remote branches
- git branch -a ; See all local & remote branches
- git checkout -b my-branch-name ; Create new branch
- git checkout my-branch-name ; Switch to a Branch In Your Local Repo
- git checkout -- {file_path} ; rollback local changes that wasn't committed yet
- git merge my-branch-name ; merge another branch into the current branch
- git push origin --delete my-branch-name ; Delete a remote branch
- git branch -d my-branch-name ; Delete local branch
- git reset --soft HEAD~1 ; Undo last Git Commit (you then can see all the committed files under the 'Changes' in the Git section of the IDE) 
- git reset --hard origin/develop ; reset local branch to remote branch (delete all local changes done on develop branch)
<br>

**Force pull on a branch**
- git fetch --all
- git reset --hard origin/master