# Chapter 35: Terminal, External Tools, and Workflows

NetBeans includes an Output window and can integrate with system terminals and external tools. Knowing a few command-line basics helps reproduce IDE builds, inspect Git, and follow project documentation. Run commands from the correct project directory and understand what they change before executing them.

## 1. Find the project root

The project root commonly contains `pom.xml`, `build.gradle`, `build.xml`, or `.git`. Use the terminal's current directory command (`pwd` in Unix-like shells; `Get-Location` in PowerShell) to verify where a command will run. A build command from the wrong folder may fail or affect another project.

Useful commands:

```text
git status
java -version
mvn -version
```

Use commands available for your chosen build tool. Prefer the project's wrapper when it exists.

## 2. Run a build from a terminal

Maven wrapper examples:

```text
./mvnw test
```

On Windows PowerShell, `./mvnw.cmd test` (or `mvnw.cmd test`) is typical. Gradle wrapper: `./gradlew test` or `gradlew.bat test`. Ant: `ant -p` lists targets when Ant is installed. Follow the project's README for exact tasks.

Terminal output is often easier to copy into an issue or CI log. Record the command, JDK, and first meaningful error to make reports reproducible.

## 3. Configure external tools carefully

Project properties may define external commands, environment variables, or working directories. Use portable paths or project-relative values where possible. Avoid machine-specific paths in shared config. Treat shell commands as executable code; do not paste untrusted command strings into a terminal.

## 4. Environment variables and secrets

Environment variables can configure local development. In PowerShell, `$env:APP_MODE = "dev"` sets a variable for the current session. Do not place passwords or access tokens in command history or committed scripts. Prefer a protected secret store for shared environments and remove variables from shells where sensitive values were used.

## 5. Automate repetitive tasks

Use a documented build task, script, or IDE action for routine work. Keep scripts short, predictable, and safe to run. A script should fail clearly on errors and avoid deleting directories outside its intended build output. Review shell differences between PowerShell, Bash, and CMD.

## Exercises

### Exercise 1: Verify working directory

Why check the current directory before running `git status` or a build command?

**Answer:** It ensures the command acts on the intended repository/project and avoids confusion or accidental changes elsewhere.

### Exercise 2: Choose the wrapper

What should you prefer when a repository includes a Maven or Gradle wrapper?

**Answer:** Use the checked-in wrapper so the build uses the version selected by the project.

### Exercise 3: Safe automation

Why should a cleanup script restrict deletion to a known build directory?

**Answer:** To avoid deleting source, user data, or unrelated files if a variable or working directory is wrong.

## Challenges

### Challenge 1: Reproduce an IDE failure

Copy the build task shown by the IDE, run the equivalent wrapper command in a terminal, and record the first error.

**Answer:** The exact command depends on the project. Include the working directory, wrapper task, JDK output, and first error line so another developer can reproduce it.

### Challenge 2: Create a safe helper script

Write a script that runs tests and stops when they fail. Do not include secrets or cleanup commands.

**Answer:** For a Windows batch wrapper, `call mvnw.cmd test` followed by checking `%ERRORLEVEL%` is one option. In PowerShell, run `./mvnw.cmd test` and inspect `$LASTEXITCODE`; return a nonzero exit code on failure. Adapt to the actual build system.

## Key takeaways

- Verify the terminal's current directory before running commands.
- Use the project's build wrapper for repeatable builds.
- Keep paths portable and scripts narrowly scoped.
- Treat commands copied from websites or issues as code to review.
- Never put secrets in command history or version-controlled scripts.

## Further reading

- [PowerShell documentation](https://learn.microsoft.com/powershell/)
- [Git documentation](https://git-scm.com/doc)
- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
