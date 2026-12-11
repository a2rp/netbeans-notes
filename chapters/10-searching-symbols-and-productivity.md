# Chapter 10: Searching, Symbols, and Productivity

## Search by the thing you need

Large projects become easier to work in when you search by meaning rather than repeatedly opening folders. NetBeans offers actions for finding files, Java types, symbols, text, and usages. Menu names and shortcuts vary, so use the Search menu or the action list/keymap in your installed version to find the current command.

Common search goals:

- **Find a file:** locate a filename such as `TaskService.java`.
- **Find a type:** jump to a class or interface by its declared name.
- **Find a member:** navigate to a method/field in the current file or project.
- **Find usages:** understand where a method or variable is referenced.
- **Find text:** search literal text across source files, comments, and resources.
- **Find an action:** search the IDE's commands when you know what you want to do but not which menu contains it.

## Search symbols instead of guessing

Suppose a project has this interface and two implementations:

```java
public interface MessageSender {
    void send(String recipient, String message);
}
```

Rather than search all files for the word `send`, use the IDE's symbol navigation to open `MessageSender`, then Find Usages to locate code that implements or calls it. Symbol-aware actions understand Java declarations better than plain text search.

Text search still matters. Search for an exact user-visible label, configuration property, or log message. Choose the project or folder scope so results are relevant.

## Search scope and results

Before searching, decide the scope:

1. Current file for a small local edit.
2. Current project for a feature change.
3. Open projects or a selected folder for cross-module work.
4. Dependency/source libraries only when you intentionally inspect external code.

A global search may find generated output, test fixtures, build directories, or vendored sources. Read the path in each result before editing. Exclude build/cache directories if the search tool offers scope filters.

Example: searching for `https://api.example.test` might find a test fixture and a production client. Do not replace both automatically; determine what each occurrence represents.

## Regular expressions: powerful but easy to overuse

Some text search actions support regular expressions. A regular expression such as:

```regex
TODO|FIXME
```

can find either marker. If you are looking for literal text that contains regex characters such as `.`, `?`, or `(`, escape them or switch to literal search. Preview results before applying a replace operation.

For code-symbol changes, prefer refactoring over regex replacement. A regex does not understand Java scopes, overloads, or types.

## TODO comments and task lists

Comments can mark follow-up work:

```java
// TODO: handle a missing configuration file with a helpful message.
```

Use them as a temporary reminder, not a substitute for an issue tracker when work spans a team. Search TODO/FIXME markers before a release and either finish, document, or track each remaining item.

## Productivity workflow: change one method safely

Imagine `InvoiceService` has a method `calculateTotal`. A safe workflow is:

1. Search for the class or method and open its declaration.
2. Read the method and nearby tests.
3. Use Find Usages to discover callers.
4. Make a small edit or use a refactor action.
5. Inspect the diff and run focused tests.
6. Search again if the change should update call sites or documentation.

This creates a feedback loop: locate, understand, change, verify.

## Exercises and answers

1. **You need every Java call site of `calculateTotal`. Which search is best?**  
   **Answer:** Find Usages on the method symbol, because it locates references rather than every text occurrence.

2. **You want to replace a literal period in text. Why can regex mode surprise you?**  
   **Answer:** In regular expressions, `.` often means “any character.” Use literal mode or escape the period.

3. **A search result appears inside `target/` or `build/`. Should you edit it?**  
   **Answer:** Usually not. It is likely generated output. Find and edit the source/configuration that produces it.

4. **Why choose a search scope before replacing text?**  
   **Answer:** It reduces unrelated changes and prevents modifying generated files, tests, or separate modules unintentionally.

## Challenge: plan a safe rename

You must rename `calculateTotal` to `calculateSubtotal`. Write a safe sequence and describe one place that text search may still be needed after a code refactor.

### Example solution

Use Java's Rename refactoring on the method declaration, preview affected call sites, and apply the change. Run the focused tests and inspect the version-control diff. Then search documentation, release notes, or serialized strings for old text if those places are not linked Java symbols. Do not blindly replace every occurrence.

## Key takeaways

- Use symbol navigation for Java declarations and usages; use text search for literals and documentation.
- Scope searches before making broad changes.
- Preview replace operations and avoid editing generated build output.
- Search, understand, change, and verify in a repeatable loop.

## Official references

- [Apache NetBeans help and learning trails](https://netbeans.apache.org/front/main/help/)
- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
