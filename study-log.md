
# Git Study Log

## 1. Git Commit History

The following is the actual output of `git log --oneline`, captured before creating this study log.

```text
bfadc3b (HEAD -> html-css-notes-week2-20) docs: add CSS selectors and box model
fd47a24 docs: expand HTML notes with semantic elements
5efd813 docs: add initial HTML and CSS notes
e8d0fff (origin/week-1-version-control, origin/tracking-changes-with-git-week1-43, origin/main, origin/html-css-notes-week2-20, origin/HEAD, main) Initial commit
```

## 2. Explanation of Each Commit

### Commit 1: Initial Commit

Commit ID: e8d0fff

This is the original commit already present in the repository before starting this assignment. It represents the initial project baseline.

### Commit 2: Initial HTML and CSS Notes

Commit ID: 5efd813

Created two files, html-notes.md and css-notes.md. Added basic HTML structure, common HTML tags, attributes, forms, CSS syntax, types of CSS, and common CSS properties.

### Commit 3: Expanded HTML Notes

Commit ID: fd47a24

Updated html-notes.md by adding semantic HTML elements such as header, nav, main, section, article, and footer. Also explained their benefits.

### Commit 4: Added CSS Selectors and Box Model

Commit ID: bfadc3b

Updated css-notes.md by adding CSS selectors, including element, class, ID, and universal selectors. Also explained the four parts of the CSS Box Model: content, padding, border, and margin.

## 3. Two Common Beginner Mistakes in Git

### Mistake 1: Committing Sensitive Information

Beginners sometimes accidentally commit passwords, API keys, access tokens, or other private information.

How to avoid it:

- Never store passwords or API keys directly in project files.
- Add sensitive files such as .env to .gitignore.
- Review changes using git status and git diff before committing.
- If a secret is accidentally pushed, revoke or rotate it immediately.

### Mistake 2: Creating Huge Mixed Commits

Beginners sometimes combine many unrelated changes into one large commit. This makes it difficult to understand what changed and find errors.

How to avoid it:

- Divide work into smaller tasks.
- Commit related changes together.
- Use git add with specific filenames.
- Write clear and meaningful commit messages.

## 4. Conclusion

Git helps developers track changes, maintain project history, and collaborate safely. Meaningful commits make it easier to understand project development and avoid mistakes.
