# Git Remote Sync Assignment

## 1. Grocery App Repository

GitHub repository:
https://github.com/Prerana-8/grocery-app

Local repository:
Downloads/grocery-app

Second cloned repository:
Downloads/grocery-app-second-copy

## 2. Initial Push Output

Command:
git push -u origin main

Output:

info: please complete authentication in your browser...
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 8 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 644 bytes | 161.00 KiB/s, done.
Total 4 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/Prerana-8/grocery-app.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.

## 3. Clone Output

Command:
git clone https://github.com/Prerana-8/grocery-app.git grocery-app-second-copy

Output:

Cloning into 'grocery-app-second-copy'...
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (4/4), done.
remote: Total 4 (delta 0), reused 4 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (4/4), done.

## 4. Second Commit and Push Output

Commands:
git add README.md
git commit -m "docs: update grocery app from second clone"
git push

Commit output:

[main fd923ee] docs: update grocery app from second clone
 1 file changed, 5 insertions(+)

Push output:

Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 8 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 435 bytes | 217.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/Prerana-8/grocery-app.git
   8d4f4e4..fd923ee  main -> main

## 5. Pull Output

Command:
git pull origin main

Output:

remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 1), reused 3 (delta 1), pack-reused 0 (from 0)
Unpacking objects: 100% (3/3), 415 bytes | 8.00 KiB/s, done.
From https://github.com/Prerana-8/grocery-app
 * branch            main       -> FETCH_HEAD
   8d4f4e4..fd923ee  main -> origin/main
Updating 8d4f4e4..fd923ee
Fast-forward
 README.md | 5 +++++
 1 file changed, 5 insertions(+)

## 6. Verification

Latest commit:

fd923ee docs: update grocery app from second clone

Previous commit:

8d4f4e4 chore: initialize grocery app project

The original repository successfully received the changes from the second clone. The working tree is clean.

## 7. Real-Life Workflow: Two Developers Sharing a Repository

Imagine two developers, Developer A and Developer B, working on the same Grocery App project.

1. Both developers clone the same GitHub repository to their computers.
2. Developer A makes changes to the project, commits them and pushes the changes to GitHub.
3. Developer B runs `git pull origin main` to download the latest changes.
4. Developer B can then continue working with the updated project.
5. Both developers regularly synchronize their local copies to avoid outdated code.
6. In a professional team, developers generally work on separate feature branches and use pull requests to review changes before merging into main.

### What is origin?

`origin` is the default name Git gives to a remote repository. In our project, it points to:

https://github.com/Prerana-8/grocery-app.git

We use commands such as `git push origin main` and `git pull origin main` to communicate with this remote repository.

### What is main?

`main` is the primary branch of the repository. It contains the main version of the project.

Developers can create other branches to work on separate features without directly changing the main branch.

## 8. Conclusion

In this assignment, I created a Grocery App repository, pushed it to GitHub, cloned it into another location, committed and pushed a change from the second copy, and pulled that change into the original copy.

This exercise helped me understand Git initialization, commits, remote repositories, cloning, pushing, pulling, origin and main.
