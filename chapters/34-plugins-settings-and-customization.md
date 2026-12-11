# Chapter 34: Plugins, Settings, and Customization

NetBeans plugins add or extend language, framework, server, and productivity features. Settings let you adapt the editor and keymap to your workflow. Customize deliberately: every plugin adds code and sometimes maintenance or compatibility requirements.

## 1. Find and install a plugin

Use the IDE's Plugins manager or the official Apache NetBeans Plugin Portal. Check the plugin's purpose, supported NetBeans versions, publisher, update source, and recent maintenance. A plugin that supports an older release may not work with the current IDE.

Install only what you need. Review requested permissions or update-center details where available, restart when requested, and test in a project. Avoid downloading plugin archives from unknown mirrors.

## 2. Manage updates and compatibility

Before a major IDE update, check critical plugin support and back up or version-control your projects. If a plugin breaks, disable it and restart to isolate the cause. Do not update production project dependencies merely to satisfy an unrelated IDE plugin unless the project needs that change.

## 3. Editor settings

Options/preferences commonly include fonts, indentation, code formatting, editor hints, file encodings, and keymaps. Set consistent formatting rules for a team and store shared rules with the project when possible. Local color themes and window layout are usually personal preferences.

For example, choose UTF-8 consistently and configure indentation according to the repository style. If the IDE rewrites many files, inspect the diff to distinguish formatting noise from meaningful edits.

## 4. Keymaps and productivity

You can select a preset keymap or customize shortcuts. Keep a small personal reference for frequently used actions such as Navigate to File, Find in Projects, Rename, Format, and Debug. Shortcuts vary by operating system and keymap, so use the menu action name when helping someone else.

## 5. Reset and export settings

The user directory stores settings, caches, and logs. Resetting or deleting it can remove custom configuration, so first identify the exact directory through the IDE and back up important settings. Prefer the IDE's supported import/export or reset actions where available. Do not delete an unknown folder because its name resembles a cache.

## Exercises

### Exercise 1: Evaluate a plugin

List three checks before installing a plugin.

**Answer:** Check its source/publisher, supported NetBeans versions, and maintenance/update history. Also confirm that it provides a needed capability.

### Exercise 2: Shared versus personal settings

Should a team's Java formatter rules live only in one developer's user directory?

**Answer:** No. Put shared formatting rules in a project-level configuration when the tool supports it; personal themes and window layout can remain local.

### Exercise 3: Diagnose a plugin problem

The IDE crashes after installing a plugin. What is a reasonable isolation step?

**Answer:** Disable the plugin using the IDE's supported plugin management/recovery process and restart. Check plugin compatibility and logs before changing project source.

## Challenges

### Challenge 1: Make a team setup note

Document the NetBeans release, required plugins, JDK, and shared formatter settings for a sample project.

**Answer:** Include only necessary tools, official download/update sources, version compatibility, and steps to verify setup. Do not include user-specific absolute paths or credentials.

### Challenge 2: Customize safely

Change a formatting preference and format one small Java file. Inspect the diff and undo unrelated changes.

**Answer:** Review with `git diff`; keep the focused file change only if it matches project style. Revert formatting-only noise before committing.

## Key takeaways

- Install plugins from trusted sources and verify version support.
- Treat plugins as software that needs maintenance and compatibility.
- Keep team rules in shared project configuration where possible.
- Back up settings before resetting user data.
- Review diffs after formatting or code generation.

## Further reading

- [Apache NetBeans Plugin Portal](https://plugins.netbeans.apache.org/)
- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
