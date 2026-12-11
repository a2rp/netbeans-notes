# Chapter 05: First Launch, User Directories, and Settings

## Three folders with different jobs

As you begin using NetBeans, distinguish these locations:

1. **IDE installation folder:** the application files you extracted or installed.
2. **User directory:** your personal configuration, plugins, caches, and logs.
3. **Project folder:** source code and build configuration for an application.

They serve different purposes. Updating the IDE should not erase your source code, and cleaning a project's build output should not delete your IDE settings. Store projects somewhere you can back up and manage with Git, not inside the NetBeans installation directory.

Example layout:

```text
C:\Tools\Apache-NetBeans\             # IDE files
C:\Users\Asha\AppData\...\NetBeans\ # user settings/cache; actual path varies
C:\Users\Asha\Projects\              # your projects
```

These are examples only. NetBeans may select a version-specific user directory automatically. Use the IDE's **About** dialog or the startup information to find the actual location for your installation.

## First launch checklist

1. Start NetBeans using its normal launcher.
2. If prompted for a Java runtime, select a JDK supported by that IDE release.
3. Allow the first scan and cache setup to finish.
4. Open **Help → About** and note the IDE release.
5. Locate the user directory shown in About or the IDE startup details.
6. Open **Tools → Options** (menu names may vary slightly by platform) and review settings without changing everything at once.

The first start can take longer because the IDE initializes its cache and indexes. The cache is generally rebuildable; your settings and plugins are different. Do not delete the entire user directory to solve every problem.

## User directory versus cache

The user directory keeps personal IDE state. It can include configuration files, installed plugins, logs, and cache folders. Cache contents can often be regenerated, while configuration and plugins may be valuable. Before resetting anything, close NetBeans and back up or rename the user directory so you can restore it.

If you need to test with a clean profile, NetBeans supports starting with a separate user directory via its launcher options. Check the current launcher help and release documentation for the exact switch and syntax. A separate directory is safer than deleting your normal settings.

## Workspaces and projects

NetBeans does not require a single Eclipse-style workspace folder for every project. You can create or open projects from different locations. For learning, choose a clear project root such as:

```text
C:\Users\Asha\Projects\netbeans-practice\
```

Then create one project subfolder per exercise:

```text
netbeans-practice/
├── hello-java/
├── calculator-swing/
└── library-demo/
```

Keep a project self-contained when possible. If source files or build configuration live outside the project directory, teammates and build tools may have trouble reproducing it.

## Useful beginner settings

Learn where to review these settings; you do not need to customize all of them now:

- editor font size, indentation, and line wrapping;
- automatic formatting and save behavior;
- installed plugins and update settings;
- registered Java platforms/JDKs;
- proxy or network settings if your environment requires them;
- keymap and window layout.

Prefer project-level formatting configuration when a team must share the same style. Personal font and keymap preferences usually belong to your user profile, not the source repository.

## Safe customization habits

- Change one setting at a time, then confirm the effect.
- Before installing a plugin, check that it supports your NetBeans release and comes from a trusted source.
- Keep notes about plugins required for a project; do not assume they are installed for teammates.
- Export or back up settings before a large profile reset or IDE migration.
- Do not commit your personal NetBeans cache or user directory into an application repository.

## Exercises and answers

1. **Where should Java source code live: the IDE installation folder or a project folder?**  
   **Answer:** In the project folder. The IDE installation contains application files and should be replaceable independently.

2. **NetBeans is slow during its first start. What should you do before force-closing it?**  
   **Answer:** Give initial scanning and cache setup time to finish. Check logs or resource usage if it remains stuck; first launch can take longer than later launches.

3. **Why rename or back up a user directory before resetting it?**  
   **Answer:** It preserves settings and plugins so you can restore them if the reset does not fix the issue.

4. **Should personal editor font size be committed with the application's Java source?**  
   **Answer:** Usually not. It is a personal IDE preference. Shared code formatting rules should be configured in a project/team-friendly way.

## Challenge: organize a learning computer

Create a folder plan for the IDE, Java practice projects, and backups. Explain what you would back up and what you could regenerate.

### Example solution

```text
C:\Tools\NetBeans\                 # installed IDE
C:\Users\Me\Projects\NetBeans\    # Git projects and practice apps
C:\Users\Me\Backups\NetBeans\     # exported settings and project backups
```

I back up project source and build files using Git or another backup system. I can usually rebuild project output and caches, but I preserve settings or plugins I intentionally configured. I would check the actual user directory in Help → About before making a backup or reset.

## Key takeaways

- Installation, user configuration, and project source are separate.
- Keep projects in a stable location outside the IDE installation directory.
- Caches are different from settings; back up before resetting a user profile.
- Use a separate profile to test clean-start problems when possible.

## Official references

- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
- [Apache NetBeans release/download information](https://netbeans.apache.org/front/main/download/)
