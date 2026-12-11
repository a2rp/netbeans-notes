# Chapter 03: Installing and Verifying a JDK

## The goal

NetBeans can edit a Java file, but building Java applications requires a **JDK** that contains development tools such as the Java compiler. This chapter prepares one JDK and proves that the terminal can find it before we install NetBeans.

The exact installer depends on your operating system, processor architecture, JDK vendor, and project requirements. Use the compatibility range from Chapter 02 and the official download/install instructions for the distribution you choose. For example, Eclipse Temurin is one OpenJDK distribution; Oracle also provides JDK installers. A vendor choice does not change the Java language fundamentals in this course, but license/support terms may differ.

## Step 1: choose a JDK build

Before downloading:

1. Check your operating system and whether it is 64-bit/ARM64 as applicable.
2. Choose a JDK version compatible with your NetBeans release and project.
3. Download from the JDK vendor's official page.
4. Prefer a supported installer or package format for your operating system.
5. If the vendor publishes checksums or signatures, follow its verification instructions.

Do not download a JRE-only package for this course. A JRE may run programs but does not necessarily include `javac`, the compiler required to build Java source code.

## Step 2: install it on Windows

For a Windows installer such as an `.msi` or `.exe`:

1. Open the downloaded installer from the vendor's official source.
2. Review the publisher and installation location shown by the installer.
3. Follow the installer's prompts. Administrator permission may be required for a system-wide install.
4. Note the JDK directory, for example `C:\Program Files\Eclipse Adoptium\jdk-21...` or `C:\Program Files\Java\jdk-...`.
5. Finish the installation, then open a **new** PowerShell window.

The exact folder name is machine- and version-specific. Do not copy the example path literally unless it matches your computer.

On macOS, use the official `.pkg` installer or package guidance for your selected vendor. On Linux, prefer the vendor's repository or package instructions for your distribution. Package-manager commands vary by distribution; avoid running commands from a tutorial for the wrong Linux version.

## Step 3: verify both runtime and compiler

Open a new PowerShell window and run:

```powershell
java -version
javac -version
where.exe java
where.exe javac
```

You should see a runtime version and a compiler version. Both should point to the JDK you intend to use. For example, if the JDK directory is `C:\Program Files\Java\jdk-21`, a resolved compiler path may be:

```text
C:\Program Files\Java\jdk-21\bin\javac.exe
```

If more than one result appears from `where.exe`, Windows uses the first matching command in `PATH`. You may have multiple Java versions installed; check the order before changing or removing anything.

## Step 4: understand `JAVA_HOME` and `PATH`

`JAVA_HOME` usually points to the JDK's root directory, **not** its `bin` subfolder. `PATH` includes folders Windows searches for executable commands, so it commonly contains the JDK's `bin` directory.

Example values:

```text
JAVA_HOME=C:\Program Files\Java\jdk-21
PATH includes %JAVA_HOME%\bin
```

To test a candidate JDK path in the current PowerShell session only:

```powershell
$env:JAVA_HOME = 'C:\Program Files\Java\jdk-21'
$env:PATH = "$env:JAVA_HOME\bin;$env:PATH"
java -version
javac -version
```

Replace the sample path with the real install location. These assignments affect only the current PowerShell process and programs started from it. They are useful for diagnosis before you change persistent Windows settings.

For permanent values, use Windows **Environment Variables** settings or the JDK vendor's current instructions. Be careful with `setx PATH`: writing a long expanded path can truncate or duplicate entries. Do not overwrite your existing `PATH` with only the JDK folder.

## Step 5: compile a tiny program

Create a practice folder and a file named `Hello.java`:

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("The JDK compiler works.");
    }
}
```

From that folder, run:

```powershell
javac Hello.java
java Hello
```

Expected output:

```text
The JDK compiler works.
```

`javac Hello.java` creates `Hello.class`, which contains compiled bytecode. `java Hello` starts the Java runtime and loads that class. This basic test does not prove every NetBeans feature works, but it confirms that command-line Java compilation and execution are available.

You can direct compiled files into a separate output folder:

```powershell
New-Item -ItemType Directory -Force out | Out-Null
javac -d out Hello.java
java -cp out Hello
```

`-d out` chooses the output directory. `-cp out` tells the runtime where to find the class. This is the basic idea behind a build tool's compile and run tasks.

## Troubleshooting

### `java` or `javac` is not recognized

Confirm the JDK installed successfully. Open a new terminal, run `where.exe java`, and inspect whether the JDK `bin` directory is in `PATH`. You can temporarily add it to the current session as shown above.

### `java` works but `javac` does not

The command may resolve to a runtime-only installation or an old Java path. Locate the JDK compiler and ensure the JDK's `bin` folder appears before unrelated Java folders in `PATH`.

### The version is not the one you just installed

Run `where.exe java` and `where.exe javac`. Multiple installations may exist. Update the intended `PATH` entry or configure a project-specific JDK later in NetBeans; do not delete other JDKs until you know which projects use them.

### The installer is blocked or unsigned

Download again from the vendor's official site. Follow that vendor's signature/checksum instructions and ask an administrator if the machine is managed by an organization. Do not bypass operating-system security prompts for an unknown installer.

## Exercises and answers

1. **What is the difference between `JAVA_HOME` and `PATH`?**  
   **Answer:** `JAVA_HOME` commonly points to the JDK root; `PATH` tells the shell where to search for commands such as `java` and `javac`.

2. **Why do we test both `java -version` and `javac -version`?**  
   **Answer:** The first checks a runtime executable; the second verifies the compiler tool is available. They might resolve to different installations.

3. **Why should you open a new terminal after a permanent environment-variable change?**  
   **Answer:** Existing terminals usually keep the environment values they inherited when they started.

4. **Your command prints an unexpected JDK version. What should you inspect first?**  
   **Answer:** Use `where.exe java` and `where.exe javac` to see which executable is selected and in what order the paths appear.

## Challenge: make a reproducible setup note

Write a short note for a teammate describing which JDK you installed and how you verified it. Do not include a machine-specific secret or assume your teammate's folder path is identical.

### Example solution

```text
JDK distribution: Eclipse Temurin (JDK, not JRE)
Version: 21.x (use the patch version reported on this machine)
Verification: java -version and javac -version both report 21.x
Build check: compiled and ran Hello.java from a clean practice folder
Note: installation path differs by operating system; project build files define the required target.
```

## Key takeaways

- Install a JDK from an official vendor source and match the NetBeans/project requirements.
- Verify `java` and `javac` and inspect their resolved paths.
- `JAVA_HOME` points to the JDK root; `PATH` locates executable commands.
- Compile and run a tiny class before troubleshooting the IDE.

## Official references

- [Eclipse Temurin installation](https://adoptium.net/installation/)
- [Eclipse Temurin releases](https://adoptium.net/temurin/releases/)
- [Oracle JDK installation guides](https://docs.oracle.com/en/java/javase/26/install/)
- [Oracle Java PATH guidance](https://docs.oracle.com/javase/tutorial/essential/environment/paths.html)
