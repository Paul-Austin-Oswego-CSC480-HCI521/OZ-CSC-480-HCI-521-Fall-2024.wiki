# Delete your branch
* If you created your own branch and downloaded it to your pc, delete the OZ-CSC-480-HCI-521-Fall-2024 folder in your file explorer.
  * To find where you downloaded it to, open VSCode -> File -> open recent (here you can see the file path)
* The extra branches on GitHub have already been removed.

***


# Fork the repo
* On GitHub.com, navigate to the PavlAvstin/OZ-CSC-480-HCI-521-Fall-2024 repository.
* In the top-right corner of the page, click Fork.
  * Uncheck "Copy the main branch only"
  * Click "Create Fork"

***


# Clone the forked repo
* You are now looking at a fork of the OZ-CSC-480-HCI-521-Fall-2024 repo, but you still need to download it to your pc.
* Click "Code"
* Clone the repo by following [these instructions](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository?tool=webui#cloning-a-repository)
* Open in VSCode

***


# Install and run NPM
* Navigate to gui-init by clicking the main branch in the bottom left (blue bar)
* Open new terminal
  * type 'cd frontend', hit enter
  * type 'npm i', hit enter
  * type 'npm run dev', hit enter

***


# Commit changes
* if you make any changes and want to commit them to gui-init, save your files and:
* in VSCode, navigate to source control (left side-bar)
* under "Changes", click the + icon on each file you want included in the commit
* write description of changes and click commit
* sync changes

***


# Sync Fork with Original Repo
By doing this, you will be able to “fetch” the original repo. This means you can update your code to whatever is in the original repository. 
* 1. Open your cloned repository
* 2. Open the terminal inside your repository
* 3. Run this command
  * git remote add upstream https://github.com/Paul-Austin-Oswego-CSC480-HCI521/OZ-CSC-480-HCI-521-Fall-2024 
* 4. Check if it worked
  * git remote -v 
  * If there is an upstream value, then you have added it

***


# Fetching + Merging:
To fetch is to grab the changes in the original repo (this)
To merge is to combine your own forked repo with the changes in the original repo 

* I. Through the website
  * If you go to your forked repo in the website, then you can click “sync fork” and it’ll work
* II. Through Terminal 
  * Fetch the upstream branch
    * git fetch upstream
  * Merge upstream with your current branch
    * git merge upstream/[branch-name]