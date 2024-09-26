# GUI Contribution Guide
## 1. Set Up a Fork of the Repository
1. Navigate to the [repository homepage](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/OZ-CSC-480-HCI-521-Fall-2024)
2. In the top-right of the main section of the page, click the `Fork` button
3. On the following menu:
    - Uncheck the `Copy the main branch only` checkbox
    - Click the `Create Fork` button to create a fork of the repository on your own GitHub account
4. Your web browser will then automatically display the forked repository on your own GitHub account (stay on this page for later)

## 2. Set up a Frontend Development Environment on Your Computer
1. Install a code editor like [VSCode](https://code.visualstudio.com/Download)
2. Install Git if needed
    - On Windows: install [GitHub Desktop](https://desktop.github.com/download/) to automatically install git
    - On Mac or Linux: follow [this guide](https://github.com/git-guides/install-git)
3. Install Node and NPM if needed
    - On Windows: download and install [NodeJS](https://nodejs.org/en/download/prebuilt-installer) and NPM will be installed automatically
    - On Mac and Linux: install Node Version Manager by running `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash` in the terminal and then install NodeJS with the `nvm install node` command

## 3. Clone the Forked Repository to Your Computer
1. On the homepage for your forked repository, click the green `Code` button in the upper right of the main section of the page
2. Clone the repository
    - On Windows: follow [this guide](https://docs.github.com/en/desktop/adding-and-cloning-repositories/cloning-a-repository-from-github-to-github-desktop)
    - On Mac or Linux: 
        - Click the green `Code` button and copy the HTTPS Git URL
        - Open a terminal and change directory to your desired location for the repository
        - Clone the repository with `git clone <Your URL>`
## 4. Set up Repository on Your Computer
1. Open the repository folder (OZ-CSC-480-HCI-521-Fall-2024) in VSCode
    - The menu option is under `File > Open Folder`
2. Change to the `gui-init` branch using the branch button as [shown here](https://www.youtube.com/watch?v=H5BLEPhqxe8) 
3. Open a new terminal inside VSCode using the menu option `Terminal > New Terminal`
4. Inside the new terminal pane, change to the frontend directory using the `cd frontend` command
5. Install the required NPM modules using the `npm i` command
6. Test the environment by running `npm run dev` in the terminal and shift-clicking on the resulting link inside the terminal to open it in the browser

## 5. Make Any Needed Changes to the Files and Save

## 6. Commit and Push Your Changes to Your Forked Repository as in [This Guide](https://www.youtube.com/watch?v=B8RSMBSzFuA)
1. After committing and pushing, your changes will be on the `gui-init` branch of YOUR repository but not the main repository (Paul-Austin-Oswego-CSC480-HCI521/OZ-CSC-HCI-521-Fall-2024)
2. The cycle of changing files, committing changes, and pushing changes can be repeated until you are ready to move your contributions to the main repository

## 7. Make a Pull Request to Begin Adding Your Contribution to the Main Repository
1. On the homepage of your forked repository, it will show how many commits ahead/behind your `gui-init` branch is compared to the branch on the main repository.
2. Click the `Contribute` button and then the `Open a Pull Request` button
3. You will then see a menu where you can create your pull request
    - Make sure the branch options are set to `base: gui-init` from the main repository and `compare: gui-init` from YOUR forked repository
    - Add a title and description of what the pull request adds or changes
    - You can then either create the pull request or save it as a draft
