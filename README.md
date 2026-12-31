1. Git Fundamentals

Q1. What is Git?

Git is a distributed version control system used to track changes in source code and collaborate with other developers.

Q2. What is version control?

Version control is a system that records changes to files over time, allowing developers to view history and restore previous versions.

Q3. What is the difference between Git and GitHub?
- Git: A version control tool installed on your computer.
- GitHub: An online platform for hosting Git repositories and collaborating with others.
Q4. What is a repository?

A repository is a project folder tracked by Git. It contains project files and their version history.

Q5. What is the difference between local and remote repositories?
- Local repository: Stored on your computer.
- Remote repository: Stored on a server or platform such as GitHub.
Q6. What is Git Bash?

Git Bash is a command-line application for Windows that provides Git commands and a Bash-like terminal.

Q7. What does git init do?

It initializes a new Git repository in the current directory.

Q8. What is the .git folder?

It is a hidden directory containing Git's internal data, configuration, objects, branches, and commit history.

Q9. What is HEAD in Git?

HEAD is a reference that normally points to the currently checked-out branch or commit.

Q10. What is the default branch in Git?

Modern Git installations commonly use main as the default branch, although the name can be configured.
2. Git Configuration, Staging and Commits
Q11. Why do we configure username and email in Git?

Git uses these details to identify the author of commits.

Q12. What is the difference between global and local Git configuration?
- Global: Applies to all repositories for your user account.
- Local: Applies only to the current repository.
Q13. What is the staging area in Git?

The staging area is an intermediate area where changes are prepared before being committed.

Q14. What is the difference between git add and git commit?
- git add: Stages changes.
- git commit: Saves the staged changes as a commit in Git history.
Q15. What is a commit?

A commit is a snapshot of staged changes, recorded with a unique ID and commit message.

Q16. What is the difference between git status and git log?
- git status: Shows the current state of files.
- git log: Shows commit history.
Q17. What does git diff do?

It displays differences between versions of files.

Q18. What is the difference between git diff and git diff --staged?
- git diff: Shows unstaged changes.
- git diff --staged: Shows changes staged for the next commit.
Q19. What is a commit hash?

A commit hash is a unique identifier generated for a Git commit, commonly represented as a SHA-1 hash.

Q20. What does git log --oneline do?

It displays commit history in a compact, one-line-per-commit format.
3. GitHub, Remote Repositories and Synchronization
Q21. What is a remote in Git?

A remote is a reference to another repository, usually hosted on GitHub or another Git server.

Q22. What is origin in Git?

origin is the conventional default name given to the remote repository from which a project was cloned.

Q23. What does git clone do?

It downloads a remote repository and its Git history to your local computer.

Q24. What is the difference between git fetch and git pull?
- git fetch: Downloads remote changes without integrating them into your current branch.
- git pull: Fetches remote changes and integrates them into your current branch, usually through merge or rebase depending on configuration.
Q25. What does git push do?

It uploads local commits to a remote repository.

Q26. What does git pull origin main do?

It fetches changes from the remote origin repository's main branch and integrates them into the current branch.

Q27. What does git push -u origin main do?

It pushes the local main branch to origin and sets the upstream tracking relationship.

Q28. What is an upstream branch?

An upstream branch is the remote branch associated with a local branch. Git uses it as a default reference for operations such as pull and push.

Q29. What is origin/main?

It is a remote-tracking branch representing the latest fetched state of the remote main branch.

Q30. What happens if two developers push changes to the same branch?

If the remote has commits that the local branch does not contain, Git may reject the push. The developer must first integrate the remote changes and then push again.
4. Git Branching and Merging
Q31. What is a branch in Git?

A branch is an independent line of development that allows developers to work on features or fixes without directly changing the main branch.

Q32. Why do developers use branches?

Branches allow multiple developers to work on different features independently and safely.

Q33. What is the difference between git branch and git switch?
- git branch: Lists, creates, or deletes branches.
- git switch: Changes the currently checked-out branch or creates and switches to one.
Q34. What does git switch -c feature-login do?

It creates a new branch called feature-login and switches to it.

Q35. What is Git merge?

Merge combines changes from one branch into another branch.

Q36. What is a fast-forward merge?

A fast-forward merge occurs when the target branch has no new commits that diverge from the branch being merged. Git simply moves the target branch pointer forward.

Q37. What is a three-way merge?

A three-way merge combines two branch histories using their common ancestor and the latest commit from each branch.

Q38. What is a merge conflict?

A merge conflict occurs when Git cannot automatically combine changes, often because two branches modify overlapping parts of the same file.

Q39. How do you resolve a merge conflict?
1. Open the conflicted file.
2. Identify the conflict markers.
3. Edit the file to keep the correct content.
4. Run git add.
5. Complete the merge with git commit if Git requires it.
Q40. What is the difference between git branch -d and git branch -D?
- -d: Safely deletes a branch if Git considers it merged.
- -D: Force-deletes a branch, even if it has unmerged changes.
5. GitHub Pull Requests and Collaboration
Q41. What is a Pull Request (PR)?

A Pull Request is a request to review and merge changes from one branch into another branch on GitHub.

Q42. Why are Pull Requests important?

They support code reviews, collaboration, discussion, automated checks, and controlled merging.

Q43. What is the difference between a branch and a Pull Request?

A branch is a line of development in Git. A Pull Request is a collaboration workflow for proposing changes from one branch into another.

Q44. What are the common Pull Request merge strategies?
- Merge commit
- Squash and merge
- Rebase and merge
Q45. What is a code review?

A code review is the process of examining code changes to identify bugs, improve quality, and ensure coding standards are followed.

Q46. What does “Request Changes” mean in a Pull Request?

It means the reviewer wants the author to make corrections before approving the changes.

Q47. What is a fork in GitHub?

A fork is a personal copy of another user's repository under your GitHub account.

Q48. What is the difference between fork and clone?
- Fork: Creates a copy of a repository on your GitHub account.
- Clone: Downloads a repository to your local computer.
Q49. What is the upstream remote?

It usually refers to the original repository from which a fork was created.

Q50. What are GitHub Issues used for?

GitHub Issues are used to track bugs, feature requests, tasks, and project discussions.
6. Git Stash, Reset, Revert and Reflog
Q51. What is Git stash?

Git stash temporarily saves working-directory changes so you can work on something else without committing them.

Q52. What is the difference between git stash apply and git stash pop?
- apply: Restores stashed changes but keeps the stash entry.
- pop: Restores stashed changes and removes the stash entry if restoration succeeds.
Q53. Does git stash include untracked files by default?

No. Use git stash -u to include untracked files.

Q54. What is Git reset?

Git reset moves the current branch pointer to another commit and can also change the staging area and working directory.

Q55. Explain the three types of Git reset.
Command	Effect
git reset --soft	Moves HEAD; keeps changes staged
git reset --mixed	Moves HEAD; unstages changes but keeps file modifications
git reset --hard	Moves HEAD and discards staged and working-directory changes
Q56. What is Git revert?

Git revert creates a new commit that reverses the changes introduced by an earlier commit.

Q57. What is the difference between reset and revert?
- Reset moves a branch pointer and can rewrite local history.
- Revert creates a new commit that undoes previous changes without removing the original commit.
Q58. Which is safer for undoing a commit already pushed to a shared branch: reset or revert?

Usually git revert, because it preserves the existing shared history.

Q59. What is Git reflog?

Git reflog records changes to local references such as HEAD and helps locate commits that are no longer referenced by a branch.

Q60. What does git clean do?

It removes untracked files or directories. It should be used carefully because deleted files may be difficult to recover.
7. Git Cherry-Pick, Tags and Rebase
Q61. What is Git cherry-pick?

Cherry-pick applies the changes from a specific commit onto the currently checked-out branch.

Q62. When do we use cherry-pick?

When we need a particular commit from another branch without merging the entire branch.

Q63. What is a Git tag?

A tag is a named reference to a specific commit, commonly used to identify software releases.

Q64. What is the difference between lightweight and annotated tags?
- Lightweight tag: A simple reference to a commit.
- Annotated tag: Includes metadata such as tagger, date, and message.
Q65. What is Semantic Versioning?

Semantic Versioning uses the format:

MAJOR.MINOR.PATCH
- MAJOR: Incompatible changes.
- MINOR: Backward-compatible features.
- PATCH: Backward-compatible bug fixes.
Q66. What is Git rebase?

Rebase moves or replays commits from one branch onto another base commit.

Q67. What is the difference between merge and rebase?
Merge	Rebase
Combines branch histories	Replays commits onto a new base
Preserves branch history	Creates rewritten commit history
May create a merge commit	Usually produces linear history
Does not rewrite existing commits	Replayed commits receive new IDs
Q68. Why should you avoid rebasing shared commits?

Rebase changes commit history and commit IDs. Other developers may have already based work on the original commits, causing confusion and integration problems.

Q69. What is interactive rebase?

Interactive rebase allows developers to edit commit history, such as reordering, combining, renaming, or dropping commits.

Q70. What is the difference between git push --force and git push --force-with-lease?

--force overwrites the remote branch without checking whether someone else has updated it. --force-with-lease checks the expected remote state before overwriting, making it safer.
8. GitHub Actions and CI/CD
Q71. What is CI/CD?

CI/CD is a set of practices that automates software integration, testing, delivery, and deployment.

Q72. What is Continuous Integration (CI)?

CI is the practice of frequently integrating code changes into a shared repository and automatically building and testing them.

Q73. What is Continuous Delivery?

Continuous Delivery ensures that tested software is always ready for release, although production deployment may require manual approval.

Q74. What is Continuous Deployment?

Continuous Deployment automatically releases successfully tested changes to production without requiring manual release approval.

Q75. What is GitHub Actions?

GitHub Actions is GitHub's automation platform for running workflows such as testing, building, and deploying applications.

Q76. Where are GitHub Actions workflow files stored?

Inside:
.github/workflows/


Q77. What is a workflow in GitHub Actions?

A workflow is an automated process defined in a YAML file. It can contain one or more jobs.

Q78. What is a job?

A job is a group of steps that execute on a runner.

Q79. What is a step?

A step is an individual action or shell command executed as part of a job.

Q80. What is a runner?

A runner is the machine that executes GitHub Actions jobs. Examples include ubuntu-latest, windows-latest, and macos-latest.

Q81. What is a GitHub Actions trigger?

A trigger is an event that starts a workflow, such as push, pull_request, or workflow_dispatch.

Q82. What is the purpose of actions/checkout?

It checks out the repository code onto the GitHub Actions runner.

Q83. What is the purpose of actions/setup-python?

It installs and configures the requested Python version on the runner.

Q84. What are GitHub Secrets?

GitHub Secrets are encrypted values used to store sensitive information such as API tokens, passwords, and deployment credentials.

Q85. Why should passwords and tokens not be hardcoded in workflow files?

Hardcoding secrets can expose credentials to people who have access to the repository. Secrets provide a safer way to supply sensitive values to workflows.

Q86. What happens when a GitHub Actions test fails?

The job is marked as failed. Dependent jobs that require its success generally do not run.

Q87. What is the difference between CI and CD?

CI focuses on integrating and testing code changes. CD focuses on preparing or automatically releasing tested software.
