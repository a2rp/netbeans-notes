# Chapter 07: Projects, Files, and Source Packages

## What a project represents

A NetBeans project groups source files, resources, dependencies, build instructions, and IDE actions for one application or module. The exact folder layout depends on the build system. A NetBeans project is not merely a window arrangement: the build configuration and source files should make sense outside the IDE too.

When creating a project, select the project type that matches the files and build tool you intend to use. A Maven project declares its build in `pom.xml`; a Gradle project uses a Gradle build file; an Ant project commonly has `build.xml`. Avoid mixing random files into a project and expecting NetBeans to infer a reliable build.

## Physical files and logical nodes

The Projects window can group files by purpose. The Files window helps you inspect what exists on disk. A group such as **Source Packages** is usually a friendly view of files under a configured source root, not necessarily a literal folder with that exact name.

An illustrative Maven layout:

```text
reading-list/
├── pom.xml
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   └── test/
│       ├── java/
│       └── resources/
└── README.md
```

`src/main/java` is a typical source root; `src/test/java` is a typical test source root. Build tools have conventions, and a project can configure different paths. Look at the build file if a folder is not recognized.

## Packages organize Java classes

A Java package gives classes a namespace and usually maps to folders under a source root. For example, the package declaration:

```java
package com.example.readinglist;
```

typically belongs in:

```text
src/main/java/com/example/readinglist/Book.java
```

Example class:

```java
package com.example.readinglist;

public class Book {
    private final String title;

    public Book(String title) {
        this.title = title;
    }

    public String getTitle() {
        return title;
    }
}
```

Use descriptive, lowercase package segments. Avoid the default package for real applications; named packages are easier to maintain and import. In NetBeans, use the New File/Class wizard inside a source package when possible so folder and package declaration stay consistent.

## Source code, resources, and generated output

- **Source code** is the Java you edit, usually under a configured source root.
- **Resources** are non-Java files the application reads, such as configuration or templates.
- **Tests** verify behavior and are generally separated from production source.
- **Generated output** is created by the build, often under `target`, `build`, or `dist` depending on the tool.

Do not edit generated `.class` files or copy compiled files into the source folder. If a build output folder is deleted, the build tool should be able to recreate it.

## Open and create projects safely

When opening an existing project, choose its root folder—the folder containing the build configuration or NetBeans project metadata. If the project is in Git, clone or check out the repository first, then open the working directory in NetBeans.

When creating a new project:

1. Pick a meaningful project name, such as `reading-list`.
2. Choose a location intended for development projects.
3. Select a build system/project type based on course or team requirements.
4. Confirm the project folder is separate from the IDE install and user directory.
5. Create one class inside a named package and save it.

Project wizard labels change across releases, so use the project category and description shown in your installed version.

## Rename and move with care

Renaming only a project folder in File Explorer can leave references or metadata behind. Prefer the IDE's supported rename/move action when available, or move the folder and reopen the project from the correct root. For a Git project, check `git status` afterwards and preserve build files and source. Never rename Java packages by manually moving one folder while leaving mismatched `package` declarations.

Use Java-aware **Refactor → Rename** actions for classes and packages. A refactoring can update references; a plain file rename may not.

## Exercises and answers

1. **Which folder usually contains Maven's build configuration?**  
   **Answer:** The project root typically contains `pom.xml`.

2. **Where does `package com.example.readinglist;` usually map under a Java source root?**  
   **Answer:** `com/example/readinglist/`, so the class file would commonly be `src/main/java/com/example/readinglist/Book.java`.

3. **Should you manually edit a compiled `.class` file?**  
   **Answer:** No. Edit the `.java` source and rebuild; compiled output is generated.

4. **Why might a folder appear in Files but not as a source package in Projects?**  
   **Answer:** It may not be configured as a source root or recognized project content. Check the build configuration and project type.

## Challenge: design a small project tree

Plan folders for a Java command-line app named `reading-list`, its production code, tests, and a text resource containing sample titles.

### Example solution

```text
reading-list/
├── pom.xml
├── src/main/java/com/example/readinglist/Main.java
├── src/main/resources/sample-books.txt
└── src/test/java/com/example/readinglist/BookTest.java
```

The build file is at the root. Production code and tests have separate source roots. The text file is a resource, not a Java class. A Gradle project would use its own build file but can follow a similar source layout.

## Key takeaways

- Open the project root and understand its build configuration.
- Projects and folders have logical and physical views.
- Java packages should match their source-root directory path.
- Treat build output as generated and use refactoring tools for code renames.

## Official references

- [Apache NetBeans Java SE learning trail](https://netbeans.apache.org/front/main/help/)
- [Apache Maven standard directory layout](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html)
