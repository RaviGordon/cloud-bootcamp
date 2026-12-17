# Week 2 Project – Git 

## Create a GitHub Account

![Create a Github Account](Images/git-account-create.png)

## Create a New Repository

![Create a New Repository](Images/create-new-repo.png)

## Clone the Repository Locally

![Clone the Repository Locally](Images/clone-repo.png)

## Create or Modify the README File

### Open the project in your preferred text editor 

![Modify the README File](Images/modify-readme-1.png)

### Create or update the README.md file with project information 

![Update the README](Images/readme-update-1.png)

## Use the necessary git commands to: 

### Check status of my changes:

![git status - check the status of my changes](Images/git-status.png)

### Stage my changes: 

If there were multiple files and directories to stage I would use “git add .” but there has only be changes to README.md so  “git add README.md” was used 

![Stage my changes](Images/git-add.png)

### Commit your changes with a descriptive message:

![git commit - with descriptive message](Images/git-commit.png)

### Push changes to GitHub:

![git push - pussh changes to Github](Images/git-push-1.png)

### Verify My Changes

![Verify My changes](Images/verify-changes.png)

## Exercise 2: Branching and Pull Request 

```bash
git switch -c feature/week2-git-assignment
```
![git switch -c feature/week2-git-assignment](Images/git-switch.png)

### Update the README.md file with additional information

![Update the README.md file with additional information](Images/update-2.png)

### Stage, commit, and push your changes to GitHub

```bash
git add .
git commit -m "message"
git push
```
![Stage, commit, and push your changes to GitHub](Images/push-1.png)

for first time commits :

```bash
git push --set-upstream origin <branch>
```
![git push --set-upstream origin](Images/push-upstream.png)

### Create Pull Request 

Go to your repository on GitHub and Look for the prompt to create a pull request for your recently pushed branch

![Create Pull Request](Images/pr-request.png)

### Set the compare branch to your new branch

![Set the compare branch to your new branch](Images/compare-pr.png)

### Add a title and description explaining your changes

![Add a title and description explaining your changes](Images/title-description.png)

### Create the pull request

![Create the pull request](Images/pr-2.png)

### Review and Merge the Pull Request

![Review and Merge the Pull Request](Images/review-merge.png)

### Update Your Local Repository

In your terminal, switch back to the main/master branch

```bash
git switch main 
```
![git switch main](Images/switch-2.png)

### Use the appropriate git command to pull the latest changes from GitHub

```bash
git pull  
```
![Use the appropriate git command to pull the latest changes from GitHub](Images/pull-2.png)

### Verify that your local main/master branch now contains the changes

```bash
git status  
```
![Verify that your local main/master branch now contains the changes](Images/status-2.png)
