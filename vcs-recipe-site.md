# Version Control for an Open-Source Recipe Website

## 1. What is version control, and why does the recipe website need it?

Version control is a way to record changes to files over time. It lets contributors see what changed, who changed it, and when the change was made. It also makes it possible to compare versions and return to an earlier version when something goes wrong.

An open-source recipe website may have many volunteers working on the same project. One person might add a pasta recipe, another might correct the ingredients in a cake recipe, and someone else might update the website's instructions. Version control helps everyone work on the project without losing each other's work. It keeps a history of the website, helps combine changes, and makes it easier to review contributions before they become part of the main project.

## 2. Three common problems Git helps solve

### Problem 1: Two contributors change the same part of a file

Two volunteers might edit the same recipe at the same time. For example, one changes the cooking temperature while another changes the cooking time in the same section. Git compares the changes and can combine edits that do not overlap. When changes conflict, Git marks the conflicting section so the contributors can decide which version to keep.

### Problem 2: Work gets overwritten or unfinished changes affect the main project

A contributor's update could accidentally replace someone else's work, or a new recipe feature might not be ready for the live website. Git branches let contributors work separately from the main version. They can make commits on their own branch and merge the work into the main branch after it has been checked. This reduces the risk of unfinished work affecting the main project.

### Problem 3: It is difficult to understand or undo changes

Without a history, contributors may not know who changed a recipe, why it changed, or how to restore an earlier version. Git commits save snapshots of the project's changes with messages. Commands such as `git log` and `git diff` help contributors review the history and compare versions. If a change causes a problem, it can be corrected or reverted without starting the project again.

## 3. Difference between Git and GitHub

**Git** is a distributed version control system. It is the tool that records changes to files, manages commits and branches, and helps merge work. Git can be used on a computer without an internet connection.

**GitHub** is an online platform for hosting Git repositories and collaborating with other people. It provides a website where contributors can share repositories, discuss changes, review work, and manage project tasks.

One feature provided by GitHub is a **pull request**. A contributor can push a branch to GitHub and open a pull request to propose merging those changes into another branch. Other contributors can review the changes, leave comments, and discuss them before the merge. Git itself does not provide GitHub's web-based pull request system.

## 4. Centralized vs. distributed version control

| Centralized version control | Distributed version control |
| --- | --- |
| The project history is kept in a central server. | Each contributor has a local copy of the repository, including its history. |
| Contributors usually need to connect to the central server to access shared project history and perform many version-control operations. | Contributors can commit, view history, compare changes, and create branches on their own computers. |
| If the central server is unavailable, many team operations may be blocked. | Contributors can continue much of their work while offline and share changes later. |
| Example: Subversion (SVN). | Example: Git. |

Distributed version control suits open-source volunteers because contributors may live in different places and may not always have an internet connection. With Git, a volunteer can edit a recipe, create commits, inspect earlier versions, and work on a branch while offline. When the internet is available, the volunteer can push the commits to GitHub and share the work with the project team.

## Conclusion

Version control helps an open-source recipe website keep a reliable history, protect contributors' work, and combine changes safely. Git provides the version-control tools, while GitHub provides an online place for hosting and reviewing collaborative work.
