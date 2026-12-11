# Chapter 25: GitHub, Branches, and Collaboration

GitHub hosts Git repositories and adds collaboration tools such as pull requests, reviews, issues, and automated checks. NetBeans can work with a local clone; GitHub itself is still the remote service. Keep credentials secure and use the CLI or credential manager rather than storing a token in the project.

## 1. Clone and verify a repository

Clone a repository using its HTTPS or SSH URL, then open the cloned folder in NetBeans. Verify its remote and branch in the Git view or terminal:

```text
git remote -v
git branch --show-current
git status
```

The remote URL should point to the expected owner and repository. Do not assume the currently open folder is connected to the repository you intend to update.

## 2. Use a feature branch

Create a branch for a focused change:

```text
git switch -c docs/improve-install-guide
```

Make and test the change, then commit. A branch keeps work isolated while main can remain stable. Use a name that describes the task; team conventions may differ.

## 3. Push and open a pull request

Push the branch:

```text
git push -u origin docs/improve-install-guide
```

Open a pull request on GitHub with a concise summary, reason, and test evidence. Review the diff in the PR, respond to feedback, and wait for required checks. A pull request is a proposal to integrate changes; it is not the same as a local commit.

## 4. Review conflicts and checks

If main changes while your branch is in progress, fetch and integrate the latest changes according to the repository policy (merge or rebase). Resolve conflicts by understanding both edits. After resolving, inspect the diff and rerun relevant tests. Do not resolve a conflict by blindly choosing one side for every file.

GitHub Actions or other CI can run builds and tests automatically. Read the failing job log and reproduce the same command locally where possible. A green check only validates configured checks; it does not replace a thoughtful review.

## 5. Protect collaboration and credentials

Use least-privilege access. Never paste personal access tokens into source files, issue comments, or screenshots. Use Git Credential Manager, SSH keys, or GitHub CLI authentication. If a credential is exposed, revoke it and replace it immediately. Review contribution and branch-protection rules before merging.

## Exercises

### Exercise 1: Branch purpose

Why use a feature branch instead of committing every change directly to main?

**Answer:** It isolates work for review and testing and reduces the chance that incomplete changes disrupt the shared main branch.

### Exercise 2: Pull request contents

Name two useful pieces of information in a pull request description.

**Answer:** A clear summary of the change and evidence of testing (plus motivation, screenshots, or known limitations when relevant).

### Exercise 3: Secret exposure

A token was pushed to a public repository, then deleted. Is it safe now?

**Answer:** No. It may remain in history, caches, or logs. Revoke/rotate it immediately, then follow the provider's guidance to remove sensitive history if needed.

## Challenges

### Challenge 1: Practice a branch workflow

Create a branch, edit a small documentation sentence, commit it, push it, and open a draft PR. Do not merge unless the repository process permits it.

**Answer:** Example flow: `git switch -c docs/clarify-setup`, edit, inspect diff, `git add` the file, commit, then `git push -u origin docs/clarify-setup`. The PR should summarize the edit and checks. Exact branch and URL depend on your account.

### Challenge 2: Diagnose a failed CI job

Choose one failed workflow step. Find the first error, reproduce its command locally, and identify whether the cause is source, environment, or configuration.

**Answer:** Results depend on the job. Record the first meaningful log error, run the same build/test command with the same JDK and configuration, then fix and rerun. Do not infer success only from the final job status.

## Key takeaways

- Verify repository remote and branch before working.
- Use focused branches and pull requests for collaboration.
- Review changes and tests before merging.
- CI checks are useful evidence but not a substitute for review.
- Revoke exposed credentials even if the file was later deleted.

## Further reading

- [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests)
- [GitHub CLI manual](https://cli.github.com/manual/)
