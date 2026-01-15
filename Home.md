# Welcome to the BossMod Wiki

This Wiki is a practical knowledge base for working with the BossMod (bmr) codebase and creating new boss modules.

It is written in plain English and is aimed at:
- People who want to **browse and understand the code**
- People who want to **build new boss modules**
- People who want to **contribute fixes or improvements**

If you’ve never worked with an open-source project before — don’t worry. This guide walks you through the exact workflow.

---

# Getting Started

There are two common ways people use this project:

1) **Browsing the code** to understand how boss modules work  
2) **Contributing modules or fixes** back to the main repository  

Both start the same way: by creating your own copy of the repository.

---

## Step 1 — Fork the repository

A fork is your personal copy of the project on GitHub.  
You can experiment safely without affecting the main project.

Follow GitHub’s official guide here:

👉 Forking a repository  
https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo

After this, you will have your own copy of the BossMod repo under your GitHub account.

---

## Step 2 — Clone your fork to your computer

Cloning downloads your fork onto your local machine so you can browse and edit the code.

Follow this guide:

👉 Cloning a repository  
https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository

This will create a folder on your computer containing the full BossMod source code.

---

## Step 3 — Pull submodules (if required)

The project may include submodule dependencies.  
If the build fails or folders are missing, you likely need to pull them.

👉 Run:

```bash
git submodule update --init --recursive
```

If you need more detail, see:  
https://stackoverflow.com/questions/16773642/pull-git-submodules-after-cloning-project-from-github

---

## Step 4 — Open the project in your editor

You can use any editor, but Visual Studio Code works well.

👉 If you use VS Code:

1) Open VS Code  
2) Click **File → Open Folder**  
3) Select the folder you cloned  

Guide:  
https://code.visualstudio.com/docs/getstarted/getting-started

Once opened, you can browse the full source tree.

---

# Keeping your fork up to date

The main BossMod repository continues to evolve.  
You should periodically sync your fork so you’re working on the latest version.

GitHub guide:

👉 Syncing a fork  
https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork

This ensures your modules and fixes stay compatible with upstream changes.

---

# Making changes properly

Open source projects use branches and pull requests to keep changes clean and reviewable.

## Create a branch for your work

👉 You should never work directly on `main`.  
Instead, create a new branch for each feature or module.

GitHub guide:  
https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-and-deleting-branches-within-your-repository

Example:

```bash
git checkout -b my-new-boss-module
```
Next Step [[Making-A-Boss-Module]]

