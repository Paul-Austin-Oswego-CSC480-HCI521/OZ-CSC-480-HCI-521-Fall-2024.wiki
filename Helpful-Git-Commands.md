# Helpful Git Commands

## Cloning
### Clone a repository
(Replace the url to clone a different repo)
- `git clone https://github.com/PavlAvstin/OZ-CSC-480-HCI-521-Fall-2024.git`

## Branches

### Create a new branch on your computer
#### Command Line
(called `my-feature` for example)
- `git checkout -b my-feature`
#### VSCode
- [See this tutorial](https://dev.to/iphiee_oma/a-complete-git-and-github-workflow-using-vs-code-only-2nel#create-a-new-branch)

### Switch to a different branch that already exists in the project locally
#### Command Line
(called `other-branch` for example)
- `git checkout other-branch`
#### VSCode UI
- [See this tutorial](https://www.youtube.com/watch?v=H5BLEPhqxe8)

### Get a new branch that was added to GitHub that does not show up in VSCode
#### Command Line
(called `new-branch` for example)
- `git fetch origin new-branch`

### Upload a local branch to GitHub

#### Command Line
(called `example` for example)
- `git push -u origin example`
#### VSCode
- Click this button in VSCode
<img alt="Upload button in VS Code" src="https://github.com/user-attachments/assets/8edb8028-a97d-4891-bded-b46d51143dc0" width="380">


