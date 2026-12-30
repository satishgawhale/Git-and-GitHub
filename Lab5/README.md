LAB 5 — Connect Git with GitHub
Open GitHub and Create a new repository “git-practice”
Understand git remote and origin
git remote (Remote means another repository hosted somewhere else, such as GitHub)
origin (origin is just a nickname and You can technically use another name)
Connect local Git to GitHub
git remote add origin https://github.com/YOUR_USERNAME/git-practice.git
This command connects your local Git repository to your GitHub repository.
Verify remote connection
git remote -v (-v means verbose)
origin  https://github.com/YOUR_USERNAME/git-practice.git (fetch)
origin  https://github.com/YOUR_USERNAME/git-practice.git (push)
Push your first project to GitHub
git push -u origin main (Set upstream tracking – “-u” establishes upstream tracking between your local main branch and remote origin/main)
Later pushes:
git push origin main 
Other important remote commands
Command	Purpose
git remote	List remote names
git remote -v	Show remote URLs
git remote add origin URL	Add remote
git remote remove origin	Remove remote
git remote set-url origin URL	Change remote URL
git push	Upload commits
git push -u origin main	Upload and set upstream
If you accidentally added an incorrect remote URL, you can correct it:
git remote set-url origin https://github.com/YOUR_USERNAME/git-practice.git
16. Git and GitHub interview questions
Q1. What is a remote repository?
A repository hosted on a server or platform such as GitHub.
Q2. What is origin?
A commonly used nickname for the default remote repository.
Q3. What is git push?
It uploads local commits to a remote repository.
Q4. What is git remote -v?
It displays configured remote repository names and their URLs.
Q5. What is upstream tracking?
It establishes a relationship between a local branch and its remote tracking branch.
Q6. Difference between Git and GitHub?
Git is a distributed version-control system. GitHub is an online platform for hosting Git repositories and collaboration.
