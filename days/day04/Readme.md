### What Resources are I have used today…

1) Git commit, branch: How Git Works: Explained in 4 Minutes [https://youtu.be/e9lnsKot_SQ?si=EkPZU4Ijl0uQtVra]

2) Git merge, rebase: Git MERGE vs REBASE: Everything You Need to Know [https://youtu.be/0chZFIZLR_0?si=8JTx2vWlb8YcRUdw]

3) Git Pull vs Fetch: git fetch vs git pull | Live Demo | Ashok IT [https://youtu.be/KmagW60Li-o?si=rID81AhkzyMW8GxW]

4) Git resolving a conflict: How to resolve merge conflicts in Git [https://youtu.be/xNVM5UxlFSA?si=tqNAtq861VF-R4Yi]

5) Git Pull Requests (PRs): How To Use GitHub Pull Requests [https://youtu.be/6EQN0gJL7y8?si=UGWGf4h9hIcWLziu]

6) Required Reviews: How to Review a Pull Request on GitHub [https://youtu.be/HZF3KUBBrSk?si=UusbQS70Glnk9ZfJ]

7) Branch Protection Rule and Rulesets: GitHub branch rules (protect your git branches) [https://youtu.be/CNCE1gts2Yw?si=N8Vgy2N8aHmeePIZ]

8) GitHub Issues: How to use GitHub issues and projects | GitHub for Beginners [https://youtu.be/c67GaAkf1BE?si=87l7baBC69oMLX0L]

9) Git Commands Cheat Sheet: 

    #### Command	Purpose
    git init	Initialize a repository \
    git clone URL	Clone a remote repository \
    git status	Check working-tree status \
    git add .	Stage changes \
    git commit -m "msg"	Commit staged changes \
    git log --oneline	View commit history \
    git branch	List local branches \
    git switch -c name	Create and switch to a branch \
    git switch main	Switch to main \
    git merge branch	Merge a branch \
    git rebase main	Rebase onto main \
    git fetch	Download remote updates \
    git pull	Download and integrate updates \
    git push	Upload commits \
    git diff	View unstaged changes \
    git stash	Temporarily save working changes \
    git merge --abort	Cancel an unfinished merge \
    git rebase --continue	Continue a paused rebase 
    
### Notes:
	
		i. Git: It is Version control system that tracks changes in code and make collaboration easy.
		ii. Commit: Saves a snapshot of your staged changes in your local git repo. A commit is local until you push it to a remote  repository.
    	
        git status
    		git add.
    		git commit -m "Commit Message"
		
		iii. Git History: A record of all the changes made to your project over time.
		iv. Git Branch: Independent line of development (Work on features without directly changing the main branch)
		
    		git branch branch_name    -> Create a branch
    		git switch branch_name     -> Switch to a branch
    		git switch -c branch_name -> Create and switch
    		git branch                           -> List Branches
    		git branch -d branch_name -> Delete a merged branch
		
		v. Git Merge: Combines changes from one branch to another
        a. Fast - Forward Merge: A Fast-Forward Merge happen when the target branch has no new commits since the feature branch was created.
        b. Three-Way Merge: It Happens when both branches have received separate commits after branching.
		vi. Git Rebase: Rebase moves or replays commits onto a different base commit. Basically, Rabase rewrites commit history.
		vii. Git Fetch: Downloads the latest changes from GitHub but does not merge them into your current local branch.
		viii. Git Pull: Downloads updates from the remote repository and integrates them into your current local branch.
			Git Pull = Fetch + Integrate
		ix. Merge Conflict: A merge conflict occurs when Git cannot automatically reconcile competing changes.
		x. Pull Requests (PRs): It is a request to merge changes from one branch to another
		xi. Review Comments: Allows developers to provide feedbacks on changes inside a pull request. Existing PR Automatically reflect the new commits
  			a. Comments 
  			b. Approve
  			c. Request Changes
		xii.  Required Reviews: Repository rules that require pull requests approval before merging.
		xiii. Branch Protection Rules and Rulesets: Branch Protection prevents developers from accidentally introducing unsafe changes into important branches. However, Ruleset is more flexible policy framework.
		xiv. GitHub Issues: It is used to track bugs, features, tasks and other project work.
		xv. GitHub Projects: Project management tool within GitHub that helps teams plan, organize, prioritize and track development work. It connects Github Issues and pull requests at one place
		xvi. .gitignore: It tells Git which untracked files and directories to ignore. It does not automatically stop tracking files already committed to Git.
		For already committed files -> git rm --cached .env
    		- Dependency Directories
    		- Temporary Files
    		- Build Outputs
    		- Local Environment Files
    		- Editor-generated files
    		- Secret and Credentials
		xvii. CI (Continuous Integration) Checks: Automated tests and validations that run whenever you push code or create a pull request in GitHub. [Automatic Quality-Control System]

### Remark: 
For Your Reference, Go through this: [https://partnersolve-my.sharepoint.com/:o:/g/personal/harishc_athneo_com/cgoPjrKaFUWrRrer2qpeoNTkEgUBQ8-qPKDNcxe0duQC949y1w]
