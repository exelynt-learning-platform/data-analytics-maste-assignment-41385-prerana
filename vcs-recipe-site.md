# Version Control Primer for an Open-Source Recipe Site

## 1. What is Version Control?

Version Control is a system that records and manages changes made to files over time. It helps developers track modifications, view previous versions, and restore files when needed.

For an open-source recipe website, many volunteers may edit the same files, add new recipes, correct ingredients, or update instructions. Version control helps manage these changes safely and keeps the project organized.

## 2. Why Developers Use Git

Git is a distributed version control system used by developers to manage and track changes in their projects.

Developers use Git because it:

- Tracks changes made to files.
- Maintains a history of project versions.
- Allows developers to create separate branches for new features.
- Helps multiple developers work on the same project.
- Allows developers to restore earlier versions when mistakes happen.
- Supports working offline and sharing changes later.

## 3. Three Common Problems Git Solves

### 1. Code Loss

Sometimes developers accidentally delete or overwrite important code. Git stores a history of committed changes, so developers can check previous versions and recover their work.

### 2. Teamwork and Collaboration Issues

When many developers edit the same files, their changes may overlap. Git helps combine changes and identifies merge conflicts so developers can resolve them without silently losing each other's work.

### 3. Difficulty Tracking Changes

In a team project, it can be difficult to know who changed a file, what was changed, and when it happened. Git maintains a history of commits with details about the changes, making project management easier.

## 4. Git vs GitHub

Git and GitHub are related, but they are not the same.

| Git | GitHub |
|---|---|
| Git is a version control system. | GitHub is an online platform for hosting Git repositories. |
| It is installed on a computer. | It is accessed through a website or application. |
| It tracks changes in project files. | It helps developers share and collaborate on projects. |
| It supports commits, branches, and merges. | It provides features such as Pull Requests and Issues. |

**Example:** Git tracks changes made to a recipe website on a computer. GitHub allows developers to upload the project and collaborate with other contributors.

**GitHub-only feature example:** Pull Requests allow contributors to propose changes and request that another person review and merge them into the main branch.

## 5. Centralized vs Distributed Version Control

### Centralized Version Control System (CVCS)

In a centralized version control system, the project and its version history are stored on a central server. Developers connect to that server to access and update the project.

**Advantages:**
- One central place stores the project.
- Easier to manage access from a central server.

**Disadvantages:**
- Developers depend on the central server.
- Working without a network connection can be difficult.
- If the central server fails, access to the project may be affected.

### Distributed Version Control System (DVCS)

In a distributed version control system, every developer has a local copy of the project and its version history. Git is an example of a distributed version control system.

**Advantages:**
- Developers can work offline.
- Changes can be committed locally.
- Developers can work independently using branches.
- Changes can be shared with others when an internet connection is available.

### Why Distributed Version Control Is Better for Open-Source Projects

Distributed version control is useful for open-source projects because contributors may work from different locations and time zones. They can download the repository, work offline, make commits, and share their changes later.

This makes Git suitable for volunteers working together on an open-source recipe website.

## Conclusion

Version control is important for managing software projects and tracking changes. Git helps developers protect their code, collaborate with others, and maintain project history. GitHub makes it easier to share projects and review contributions through Pull Requests. Distributed version control makes collaboration flexible, even when developers work offline.