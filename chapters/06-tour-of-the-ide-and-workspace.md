# Chapter 06: Tour of the IDE and Workspace

## The main parts of the IDE

The exact screen layout changes between NetBeans releases and operating systems, but most Java workflows use the same kinds of areas:

- **Menu bar and toolbar:** commands for opening, saving, building, running, and debugging.
- **Projects window:** a logical, project-oriented view of source files and project actions.
- **Files window:** a closer view of files and folders on disk, including configuration files that may be hidden in the Projects view.
- **Editor:** where you read and modify source code.
- **Output window:** build messages, program output, test results, and tool output.
- **Services window:** connected resources such as databases or servers when relevant plugins/features are available.
- **Navigator:** a context-aware outline of declarations in the active source file.

You may not see every window at startup. Open or close windows from the **Window** menu. If you accidentally close a useful window, use that menu to bring it back rather than reinstalling the IDE.

## Projects view and Files view

The Projects window shows a project in a developer-friendly structure. It may group related files under headings such as source packages, test packages, dependencies, or project files. These groups are not always literal folders on disk.

The Files window shows the physical directory structure more directly. Use it when you need to inspect files such as `.gitignore`, a build file, or resources that are not prominent in the logical project view.

Example: in a Maven project, the Projects window might show a logical **Dependencies** node. On disk, those dependency JARs are normally managed through Maven's local cache and project configuration; they are not a folder you should copy into `src/main/java`.

## Open, focus, and arrange windows

Click a window tab or its title to focus it. Drag window tabs to rearrange or dock them when supported by your platform. If a window layout becomes confusing, look for a reset/restore layout command in the Window menu or IDE options; exact names can vary by release.

Common keyboard habits:

- Use the menu's displayed shortcut as the authoritative shortcut for your operating system and keymap.
- Search Actions/commands when you remember what you want but not where its menu item lives.
- Use the Projects or Files window to select a file, then open it in the editor.
- Use the Output window to read the full build or run error before changing code.

Shortcuts differ by operating system and configured keymap. Learn the displayed shortcut from the IDE rather than memorizing a list written for a different platform.

## The output window is useful evidence

After you start a project, NetBeans may show several output tabs, such as build output and program output. Read the first meaningful error, not only the final line that says the build failed.

Example:

```text
Compiling 1 source file...
Hello.java:4: error: cannot find symbol
        System.out.println(mesage);
                           ^
```

The useful clue is that `mesage` is not defined; perhaps the variable was meant to be `message`. The final failure notice tells you the build stopped, but the compiler detail explains why.

## Use the Navigator for structure

The Navigator can show classes, methods, and fields in the active source file. It helps you jump to a method in a long file. If it is empty, make sure a source file is active and the IDE has finished parsing it. A navigator outline reflects code structure; it is not a replacement for good file organization.

## A short orientation task

When a project is open, practice this sequence:

1. Find the project in Projects.
2. Find its build file or configuration in Files.
3. Open a Java source file.
4. Locate a method through the Navigator.
5. Open Output and identify build output versus program output.
6. Close the Navigator and reopen it from Window.

The aim is to learn where things are, not to memorize every icon.

## Exercises and answers

1. **Which window gives a logical project structure?**  
   **Answer:** Projects. The Files window is more directly tied to the disk layout.

2. **You need to inspect a Maven `pom.xml`, but it is not visible in Projects. What should you try?**  
   **Answer:** Open the Files window and inspect the physical project directory, or expand the project's configuration/project files node if available.

3. **The Output window says “BUILD FAILED.” Is that enough to diagnose the problem?**  
   **Answer:** No. Read the earlier compiler or tool error that explains the root cause.

4. **You closed the Services window by accident. What is the first recovery step?**  
   **Answer:** Open the Window menu and select Services. Reinstalling the IDE is unnecessary.

## Challenge: explain a screen to a teammate

Suppose a teammate asks where to find source files, disk configuration, program output, and class members. Write down the window you would show them and one use for each.

### Example solution

- Projects: browse the application's logical structure and open a source class.
- Files: inspect the real folder and find `pom.xml` or `.gitignore`.
- Output: review compiler messages and see text printed by a running program.
- Navigator: jump to a method or field in the current Java file.

## Key takeaways

- Projects and Files show related but different views of the same project.
- Output contains diagnostic evidence; read the first specific error.
- Windows can be reopened from the Window menu and arranged to fit your workflow.
- Layout names and shortcuts can vary; use your installed IDE's menus as the source of truth.

## Official references

- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
- [Apache NetBeans help and learning trails](https://netbeans.apache.org/front/main/help/)
