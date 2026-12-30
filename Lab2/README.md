LAB 2 — Git Configuration and Default branch name

Configure your username and email and verify your configuration
git config --global –-list
git config --global user.name
git config --global user.email
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
Explanation:
•	git config — changes Git settings.
•	--global — applies the setting to all your repositories for your Windows user.
•	user.name — the name Git records on your commits.
•	user.email – Use an email associated with your GitHub account.

Configure the default branch name
When creating new repositories, you can set the default branch to main instead of the older default name master.
git config --global init.defaultBranch main
git branch -M main

Where does Git save configuration?
C:\Users\YourUsername\.gitconfig
Example contents:
[user]
    name = Rahul Sharma
    email = your-email@example.com
[init]
    defaultBranch = main
________________________________________
Common interview questions
Q1. What is git config?
It is a command used to configure Git settings such as username, email, and default branch.
Q2. What is the difference between --global and --local?
•	--global: applies to all repositories for your user.
•	--local: applies only to the current repository.
Q3. Why do we configure user.name and user.email?
Git uses them to identify the author of commits.
Q4. What is the default branch name commonly used today?
main.
Q5. How can you see all Git configuration settings?
git config –list
