Git Basics Experiment 2

Objective:
To understand the basic Git workflow, including repository creation, file tracking, committing changes, and pushing a local repository to a remote repository.

Steps:
1. Verify that Git is installed by checking the installed version using the `git --version` command.
2. View the Git configuration help using the `git help config` command.
3. Create a new project directory and navigate to it using `mkdir <project-name>` and `cd <project-name>`.
4. Initialize a new Git repository in the project directory using `git init`.
5. Create a new file and stage it using `git add <file-name>`. If the file does not exist, create it first before adding it to the staging area.
6. Save the staged changes by creating the first commit using `git commit -m "Initial commit"`.
7. Check the working directory for any uncommitted changes using `git diff`.
8. View or configure the Git username and email using `git config --global user.name` and `git config --global user.email`.
9. Connect the local repository to a remote repository using `git remote add origin <repository-url>`.
10. Push the local branch to the remote repository using `git push origin <branch-name>`.

Result: 
A Git repository was successfully created and initialized. Files were staged and committed, the local repository was linked to a remote repository, and the project was successfully pushed, demonstrating the basic Git version control workflow.
