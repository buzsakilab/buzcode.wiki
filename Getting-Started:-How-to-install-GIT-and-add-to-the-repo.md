Welcome to the buzcode git repo, your one-stop-shop for all Buzsaki lab code! This document explains how to install the code package and the lab practices for editing lab code (if you so desire). If you have any questions and for all discussion pertaining to the code in this package, please join the #code-development channel at buzsakilab.slack.com/messages/code-development/

[This link](https://gist.github.com/Chaser324/ce0505fbed06b947d962) has a nice description of the git workflow. Check it out!

# 1) INSTALL GIT  
Check out the [git tutorials](https://guides.github.com)!

**If on linux:**  

`sudo apt-get install git-all`

`git config --global user.email "you@example.com"`

`git config --global user.name "Your Name"`

**If on mac:**  
1) Get the [GitHub Desktop app](https://github.com/buzsakilab/buzcode/wiki/Getting-Started:-How-to-install-GIT-and-add-to-the-repo). 
2) Fork the the [buzcode repository](https://github.com/buzsakilab/buzcode): click "Fork"
3) Clone your forked repository to your local machine: "Clone or Download", then "Open in desktop".  
3) Select the folder on your machine where you want to keep your local copy of the repository. (NOT IN DROPBOX!)

**If on windows:**  
1) Figure it out and fill in the wiki with the instructions (will most likely be similar to mac)


# 2) GET THE BUZCODE REPO (code package)  
1) Fork your own copy of the buzcode repository (press the fork button in the upper right on the [buzcode github page](https://github.com/buzsakilab/buzcode)). This fork is your personal copy of the buzcode repository.

2) Copy the URL of the forked repository and clone it to your local machine, either via command line or desktop app. 

**(Linux) Command line:**  
`git clone URL (should be --> https://github.com/YOURGITHUBUSERNAME/buzcode)`

**(Mac/Windows) Desktop App:**  
Make sure you have the [desktop app](https://desktop.github.com).  
In your forked repository (https://github.com/YOURGITHUBUSERNAME/buzcode), click the green button "Clone or download". Then click "Open in desktop"

3) I'd recommend making a dev branch on your fork (I call mine DLdev), which you can use to work on code before pull requesting it back to buzsakilab/dev. Make sure you keep your forked repository (yourname/buzcode) up to date with buzsakilab/buzcode, by following the instructions below regularly.

# 3) HOW TO UPDATE YOUR FORKED REPO TO THE LATEST VERSION ON BUZSAKILAB/BUZCODE

**If on linux:**  
1) [Configure buzsakilab/buzcode as an _upstream_ repository for your fork](https://help.github.com/articles/configuring-a-remote-for-a-fork/) (First Time)

`cd /yourlocalcopy/buzcode`

`git remote add upstream https://github.com/buzsakilab/buzcode`

2) [Sync your fork with buzsakilab/buzcode](https://help.github.com/articles/syncing-a-fork/) (Every time)

`cd /yourlocalcopy/buzcode`

`git fetch upstream`

`git checkout master`

`git push origin master`

`git merge upstream/master`

**If on mac/windows:**  
1) If you have your own dev branch on your fork, click Branch > Merge into current branch. Merge from upstream/dev.
2) In the git desktop app, click Fetch origin
3) Click Pull/Push
4) Celebrate!

# 4) IF YOU WANT TO MAKE CHANGES TO CODE IN THE BUZSAKILAB REPO  
Before making any changes, make sure you have the most recent version of buzcode (follow #3 above)!!!

**If on linux:**
1) Make sure you have sync'd the most recent version of buzskakilab/buzcode (follow #3 above)

2) Move to a directory you'd like to make changes in the forked repository

`cd analysis/spikes/synapticTimescaleConnectivity/`

3) Copy your code or make changes here (Don't use lab member names, use a folder name that describes the analysis)

4) Change directory to the home directory of your local version of buzcode

`cd /yourlocalcopy/buzcode`

5) Add, commit, and push your changes to the online version of your forked repository
`git add -A`

`git commit -m "synapse detection added"`

`git push origin master`

6) Navigate to the original buzsakilab repo in a web browser (https://github.com/buzsakilab/buzcode)

7) Click "New pull request" (upper left button)

8) You should see your forked version and the buzsaki lab repositories.  Click "Create pull request"

You're all set!

**(Mac/Windows) Desktop App:**  
1) In the git desktop app, first make sure you have "commit"-ed and "sync"-ed your changes
2) click Update from buzsakilab/master
2.5) Fix any conflicts if they exist
3) Click Pull Request
4) Celebrate!