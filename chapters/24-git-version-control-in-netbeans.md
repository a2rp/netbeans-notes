# Chapter 24: Git Version Control in NetBeans

Git records project history as commits. NetBeans' Git integration lets you inspect changes, stage files, commit, branch, and compare revisions without leaving the IDE. The same repository can also be managed from a terminal; both interfaces operate on the same Git metadata.

## 1. Check repository status

Open a folder containing a `.git` directory. NetBeans usually detects Git and marks changed, new, and deleted files in the Projects or Files views. The Git status view shows the working tree. From a terminal, confirm with:

```text
git status
```

Before staging, review the diff. Do not commit generated output, secrets, local configuration, or files that do not belong to the task.

## 2. Stage and commit a focused change

Stage only the files you intend to include, then write a short commit message that describes the change:

```text
git add src/main/java/example/Greeter.java
git commit -m "Add greeting validation"
```

NetBeans provides equivalent staging and commit actions through its Git menus and status windows. A commit is local history; it is not automatically sent to GitHub. Use Push or `git push` when ready to publish.

## 3. Read diffs and history

Use the diff view to compare working files with the index or a previous revision. Check that the diff contains only intended edits and no accidental formatting or generated files. History helps identify when a line changed and which commit introduced it. A commit message is a summary, not a replacement for the diff.

## 4. Branches and remotes

A branch is a movable name for a line of commits. Use branches for isolated work, and keep the main branch in a known-good state when practical. A remote such as `origin` identifies another copy of the repository; `git fetch` retrieves remote history without merging it, while `git pull` fetches and integrates according to configured behavior.

Before pushing, check the current branch and remote. NetBeans offers branch, fetch, pull, and push actions, but the underlying Git rules still apply. Resolve conflicts deliberately and inspect the result before committing.

## 5. `.gitignore` and safe commits

Ignore generated files and local-only settings. Example patterns:

```gitignore
target/
build/
.idea/
*.log
```

Use patterns appropriate to the project; do not ignore source, build definitions, or shared configuration accidentally. If a secret was committed, removing it in a later commit does not erase it from history. Rotate the secret immediately and follow the repository's history-remediation process.

## Exercises

### Exercise 1: Commit or push?

What is the difference between `git commit` and `git push`?

**Answer:** Commit saves a snapshot in local repository history. Push sends local commits to a remote repository.

### Exercise 2: Review before staging

Why review a diff before committing?

**Answer:** To catch unintended edits, generated files, secrets, or missing changes before they become part of the commit.

### Exercise 3: Fetch or pull?

Which command retrieves remote commits without integrating them into the current branch?

**Answer:** `git fetch`.

## Challenges

### Challenge 1: Make a focused commit

Change one sentence in a documentation file. Inspect status and diff, stage only that file, and commit with a descriptive message.

**Answer:** A suitable sequence is `git status`, `git diff -- path/to/file`, `git add path/to/file`, and `git commit -m "Clarify setup instructions"`. Confirm the commit with `git show --stat --oneline HEAD`.

### Challenge 2: Undo an uncommitted mistake

You accidentally edited a file but have not staged it. How can you inspect and discard only that file's changes?

**Answer:** First inspect with `git diff -- path/to/file`. If you are certain you want to lose those edits, restore that path with `git restore -- path/to/file`. This is destructive to its uncommitted changes; never use it before checking the diff.

## Key takeaways

- Status and diff tell you what is about to be committed.
- Stage only the files that belong to the change.
- Commits are local; pushes publish commits to a remote.
- Fetch and pull have different integration behavior.
- Never commit secrets; rotate credentials exposed in history.

## Further reading

- [Pro Git book](https://git-scm.com/book/en/v2)
- [Apache NetBeans Git support](https://netbeans.apache.org/front/main/help/)
