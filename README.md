# \# Contributing \& Workflow Guide

# 

# Follow these steps to clone the repository, make changes via the command line, and submit a Pull Request on GitHub.

# 

# \---

# 

# \## 1. Initial Setup

# 

# This only needs to be done the first time. In the command line terminal, cd to a folder where you would like the repository to reside. Clone the repository to your computer and navigate into the project directory using the commands below. The URL can be found by pressing the green "Code" button in the repo, where you can copy either the HTTPS url (recommended) or SSH using a SSH key.


HTTPS
===

# ```bash

# git clone https://github.com/liquid-rocketry-illinois/FIS-1-HW.git

# cd FIS-1-HW

# ```


HTTPS
===

# ```bash

# git clone git@github.com:liquid-rocketry-illinois/FIS-1-HW.git

# cd FIS-1-HW

```

===

# 

# \---

# 

# \## 2. Sync Your Local Repository

# 

# Every following step needs to be done for every new task you perform. Before starting any new work, make sure your local `main` branch is up to date with the remote repository. Run the following commands in your AV-HW folder. ALWAYS CLOSE KICAD OR ALTIUM WHILE PERFORMING GIT ACTIONS IN THE TERMINAL.

# 

# ```bash

# git checkout main

# git pull origin main

# ```

# 

# \---

# 

# \## 3. Create a New Branch

# 

Never commit directly to `main`. Create and switch to a new branch with your netID (or a name of your choice).

===

# ```bash

# git checkout -b <branch-name>

# ```

# 

# \---

# 

# \## 4. Make and Stage Your Changes

# 

# Complete and save all your changes in KiCad or Altium before closing the app. Then, check to make sure your changes were recorded:

# 

# ```bash

# git status

# ```

# 

# 

# Stage all modified files for commit:

# 

# ```bash

# git add .

# ```

# 

# \---

# 

# \## 5. Commit Your Changes

# 

# Commit your staged changes with a clear, concise message describing what was changed and why:

# 

# ```bash

# git commit -m "Short summary of your changes"

# ```

# 

# \---

# 

# \## 6. Push Your Branch to GitHub

# 

# Push your local branch to the remote repository:

# 

# ```bash

# git push -u origin <branch-name>

# ```

# 

# \*(For subsequent pushes on the same branch, you can simply run `git push`.)\*

# 

# \---

# 

# \## 7. Open a Pull Request (GitHub Website / App)

# 

# 1\. Open the repository on the \*\*GitHub website\*\* or \*\*GitHub app\*\*.

# 2\. Look for the \*\*"Compare \& pull request"\*\* banner for your recently pushed branch and click it (or go to the \*\*Pull requests\*\* tab and select \*\*New pull request\*\*).

# 3\. Verify the branches:

# &#x20;  - \*\*Base:\*\* `main`

# &#x20;  - \*\*Compare:\*\* `<branch-name>`

# 4\. Add a clear title and a brief description of your changes (include any related issue numbers, e.g., `Closes #12`).

# 5\. Assign reviewers if required, then click \*\*Create pull request\*\*.

# 6\. Wait for review and automated checks to pass before merging.

# 

# Your request will be reviewed and you will either have your changes merged or be asked to change something in the event of a merge conflict.

# 

