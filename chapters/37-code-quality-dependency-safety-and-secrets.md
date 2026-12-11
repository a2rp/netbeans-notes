# Chapter 37: Code Quality, Dependency Safety, and Secrets

Code quality includes correctness, readability, maintainability, and safe handling of data and dependencies. NetBeans can show hints, warnings, and formatting feedback, but a clean editor does not guarantee secure code. Combine IDE inspections with tests, code review, and build checks.

## 1. Read warnings and hints

Warnings can reveal unused variables, unchecked conversions, deprecated APIs, or suspicious code. Fix meaningful warnings rather than suppressing them automatically. If a warning is intentional, use the narrowest suppression and explain why.

Run the project compiler and configured analysis tasks regularly. IDE hints and CI may differ because they use different JDKs, plugins, or settings.

## 2. Keep code readable

Prefer clear names, small methods, consistent formatting, and explicit error handling. Avoid overly clever expressions. Refactor duplicated logic only when the common rule is real and stable. Automated formatting should follow a shared project style and be reviewed in the diff.

## 3. Dependency safety

Before adding a library or plugin, check its source, maintenance, release, license, and transitive dependencies. Keep versions managed and update them deliberately. Use dependency reports or vulnerability checks configured by the project. A tool can report known issues, but absence of a finding does not prove a dependency is safe.

## 4. Protect secrets

Never commit passwords, API tokens, private keys, or production credentials. Use environment variables for local development or a managed secret store for deployments. Add local secret files to `.gitignore`, and provide a safe example file with placeholder values.

If a secret is committed, assume it is exposed even if the commit is reverted or the file deleted. Revoke/rotate it first; then follow GitHub and repository procedures to remove it from history if necessary.

## 5. Validate input and encode output

Treat all external data as untrusted: HTTP requests, files, environment variables, databases, and command-line arguments. Validate format and bounds. Use prepared statements for SQL and context-appropriate output encoding for HTML. Do not rely solely on client-side validation.

## 6. Review changes before publishing

Use NetBeans diff, Git status, and tests to review a change. Check for secrets, accidental files, generated output, TODOs, and unsafe defaults. A secure workflow is repeated: build, test, inspect, and review before pushing.

## Exercises

### Exercise 1: Secret already pushed

You accidentally pushed an API key, then removed it in a new commit. What is the first response?

**Answer:** Revoke or rotate the key immediately. Removing it from the latest file does not invalidate the exposed credential or erase history.

### Exercise 2: SQL input

What should an application use instead of concatenating a user name into a SQL query?

**Answer:** A parameterized query such as JDBC `PreparedStatement`.

### Exercise 3: Warning suppression

When is suppressing a compiler warning reasonable?

**Answer:** When the code intentionally triggers it, you understand the risk, and you apply a narrow suppression with a clear explanation. First check whether the code can be improved instead.

## Challenges

### Challenge 1: Secure a sample configuration

Replace a committed database password with a placeholder and read the real value from the environment.

**Answer:** Commit a safe sample such as `APP_DB_PASSWORD=replace-me` only if clearly marked and not used as a real credential; ignore the local actual config. Read with `System.getenv("APP_DB_PASSWORD")`, fail clearly when absent, and configure the real secret outside Git.

### Challenge 2: Review a dependency

Create a checklist for a new Java library.

**Answer:** Verify official artifact coordinates, source repository, current maintenance, license, supported JDK/framework versions, transitive dependencies, known vulnerability reports, and whether the library is actually needed. Record the decision and chosen version.

## Key takeaways

- IDE hints are useful but do not replace tests and review.
- Review dependency provenance, license, versions, and transitive tree.
- Rotate exposed secrets immediately; deleting a file is not enough.
- Validate inputs and encode output at trust boundaries.
- Inspect the exact diff before committing or publishing.

## Further reading

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [GitHub secret scanning](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning)
- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
