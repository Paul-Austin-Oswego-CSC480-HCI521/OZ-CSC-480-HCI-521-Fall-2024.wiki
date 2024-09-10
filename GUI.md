# :desktop_computer:  GUI Info

This is the main page for info for the GUI team. Feel free to add anything :smile: 

## :technologist: How to set up a development environment

### :window: Windows
1. Install a code editor like [Visual Studio Code](https://code.visualstudio.com/Download)

2. Open the windows command prompt
     - The command prompt can be found by searching for `cmd` in the start menu.
  
3. Install git if it is not installed
     - Check if git is installed by entering `git --version`
          - If git is installed the command prompt will show the version number
          - If the command prompt says that git is an unknown command, git is not installed
          - If git is installed you can skip installing GitHub Desktop
     - Install git by installing [GitHub Desktop](https://desktop.github.com/download/)

4. Once git is installed, you will need to set your git username and email
     - The username you need is the same as your GitHub user id on your profile
          - Configure your username by entering `git config --global user.name "your username"` in the command prompt
     - Configure your email by following [this guide](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address?platform=windows)

5. Install Node.js and npm if they are not installed
     - Check for Node.js by entering `node --version` in the command prompt
          - If there is a version number printed, Node does not need to be installed
     - Download and install Node from the [official website](https://nodejs.org/en/download/prebuilt-installer) (npm will be installed automatically)

6. Clone the repository from GitHub to your computer
     - Make or pick a folder where you want the project
     - Change your directory in the command prompt to where your chosen folder is
          - For example, enter `cd Documents\Projects` if you want the project to go inside a folder called Projects that's inside your Documents folder
     - Clone the repository following [these instructions](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository?tool=webui#cloning-a-repository)

7. Open the repository folder (`OZ-CSC-480-HCI-521-Fall-2024`) in VSCode
     - The menu option is under File > Open Folder

8. Open a new terminal in VSCode using the menu option Terminal > New Terminal

9. In the terminal, enter `cd frontend` to change to the frontend directory that holds the GUI files.

10. Install the Node.js packages needed to run the project by entering `npm i` into the VSCode terminal
     - npm will then install the packages

11. To run a live local web server using Vite to view the project in-action, enter `npm run dev` into the VSCode terminal.
     - The local web server can be stopped with the keyboard shortcut `ctrl + c`
     - This web server will automatically update when the code is changed thanks to Vite :grinning:

### :apple: Mac & :penguin: Linux
1. Install a code editor like [Visual Studio Code](https://code.visualstudio.com/Download) from the downloads site or linux repository

2. Install git following [this guide](https://github.com/git-guides/install-git)

3. Once git is installed, you will need to set your git username, email, and authentication info
     - The username you need is the same as your GitHub user id on your profile
          - Configure your username by entering `git config --global user.name "your username"` in the command prompt
     - Configure your email by following [this guide for mac](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address?platform=mac) or [this guide for linux](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address?platform=linux)
     - Authenticate git with your GitHub info by following this [guide for mac](https://docs.github.com/en/get-started/getting-started-with-git/caching-your-github-credentials-in-git?platform=mac) or [GitHub CLI for linux](https://github.com/cli/cli?tab=readme-ov-file#linux--bsd)

4. Install Node.js using [nvm](https://github.com/nvm-sh/nvm) if it is not installed already
    - Install nvm by running `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash` in the terminal
    - Install node by running `nvm install node`'

5. Clone the repository from GitHub to your computer
     - Make or pick a folder where you want the project
     - Change your directory in the command prompt to where your chosen folder is
          - For example, enter `cd Documents/Projects` if you want the project to go inside a folder called Projects that's inside your Documents folder
     - Clone the repository following [these instructions](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository?tool=webui#cloning-a-repository) for mac or `gh repo clone PavlAvstin/OZ-CSC-480-HCI-521-Fall-2024` for GitHub CLI on linux

6. Open the repository folder (`OZ-CSC-480-HCI-521-Fall-2024`) in VSCode
     - The menu option is under File > Open Folder

7. Open a new terminal in VSCode using the menu option Terminal > New Terminal

8. In the terminal, enter `cd frontend` to change to the frontend directory that holds the GUI files.

9. Install the Node.js packages needed to run the project by entering `npm i` into the VSCode terminal
     - npm will then install the packages

10. To run a live local web server using Vite to view the project in-action, enter `npm run dev` into the VSCode terminal.
     - The local web server can be stopped with the keyboard shortcut `ctrl + c`
     - This web server will automatically update when the code is changed thanks to Vite :grinning: