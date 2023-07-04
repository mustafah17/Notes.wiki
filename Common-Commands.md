### Initialise Directory
* **git clone** = download from remote repository
* **git init** = initialises current directory into local git repository 
* **git remote add origin <http/ssh>** = links local repository to remote one
* **git push -u origin master** = pushes to origin 'master' branch and sets as default
<br/>

### Status, Diff, Commit, Push
* **git status** = tells which branch your on, if its up-to-date w/origin, and if anything needs staged/committed
* **git status -s** = shortened version
* **git diff** = differences between modified and committed snapshots
* **git diff --staged** = diff between staged and committed
<br/>

* **git commit** = staged files get committed locally
* **git commit -a -m "commit no.1"** = skips having to 'add' all modified files before committing
* **git push** = pushes changes to remote
<br/>

### Logging, Removing
* **git log** = returns a log of commits
* **git log --oneline** = shortened version
* **git log -5** = parameter limits number of commits displayed
* **git log --stat** = 'git status' kind of output for each commit
* **git log --patch** = 'git diff' kind of output for each commit
<br/>

* **git rm file_name** = deletes a file
* **git rm --cached file_name** = untracks a file (but does not delete)
<br/>

### Branching
Visualisation: http://git-school.github.io/visualizing-git/
* **git branch "name"** = create new branch 
* **git checkout "name"** = moves HEAD pointer to specified branch
* **git checkout -b "name"** = does those 2 command^ in one line
* **git branch -d "name"** = delete stated branch
* **git merge "branch"** = merge current branch w/ specified one
<br/>

### Other Useful Commands
* **git pull** = pulls down changes from origin onto local
* **git reset "hashID"** = resets to a previous commit
* **git fetch** = refreshes local knowledge of origin





