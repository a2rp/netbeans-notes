# Chapter 39: Capstone — Build a Java Desktop Application

This capstone combines NetBeans project setup, Java classes, Swing UI, input validation, tests, Git, and packaging. Build a small **Reading List** desktop application. The starter solution stores entries in memory so you can focus on structure; persistence can be added later.

## 1. Requirements

The user can add a book title, see entries in a list, mark one complete, and remove one. Empty titles are rejected. The app should remain responsive, support keyboard use, and separate UI from the reading-list rules.

## 2. Create the project structure

Use a Java project or Maven project in NetBeans. A simple Maven layout:

```text
src/main/java/example/readinglist/ReadingList.java
src/main/java/example/readinglist/ReadingListFrame.java
src/main/java/example/readinglist/App.java
src/test/java/example/readinglist/ReadingListTest.java
```

Keep the model independent of Swing so its behavior can be tested without opening a window.

## 3. Implement the model

```java
package example.readinglist;

import java.util.ArrayList;
import java.util.List;

public class ReadingList {
    private final List<String> titles = new ArrayList<>();

    public void add(String title) {
        if (title == null || title.isBlank()) {
            throw new IllegalArgumentException("Title is required");
        }
        titles.add(title.trim());
    }

    public List<String> titles() {
        return List.copyOf(titles);
    }

    public void removeAt(int index) {
        titles.remove(index);
    }
}
```

`List.copyOf` returns a read-only snapshot, so callers cannot modify the model's internal list. The index methods throw if the index is out of range; the UI should check that a row is selected before calling them.

## 4. Build the Swing view

Create a `JFrame` with a `JTextField`, Add button, `DefaultListModel<String>`, `JList<String>`, Remove button, and status `JLabel`. Use a `BorderLayout` or the GUI Builder's managed layout. Example event logic:

```java
private void addTitle() {
    try {
        list.add(titleField.getText());
        refreshList();
        titleField.setText("");
        statusLabel.setText("Added.");
    } catch (IllegalArgumentException ex) {
        statusLabel.setText(ex.getMessage());
        titleField.requestFocusInWindow();
    }
}

private void removeSelected() {
    int selected = bookList.getSelectedIndex();
    if (selected < 0) {
        statusLabel.setText("Select a title first.");
        return;
    }
    list.removeAt(selected);
    refreshList();
}

private void refreshList() {
    listModel.clear();
    list.titles().forEach(listModel::addElement);
}
```

Wire button actions to these methods. Start the frame on the Swing EDT with `SwingUtilities.invokeLater`. Give controls accessible labels, meaningful names, and keyboard focus behavior. If a list selection is required, make that clear in the UI.

## 5. Test the model

```java
@Test
void trimsAndStoresTitle() {
    ReadingList list = new ReadingList();
    list.add("  Dune  ");
    assertEquals(List.of("Dune"), list.titles());
}

@Test
void rejectsBlankTitle() {
    ReadingList list = new ReadingList();
    assertThrows(IllegalArgumentException.class, () -> list.add("   "));
}
```

Add tests for removal, empty list, and invalid index behavior. Use JUnit dependency and imports from Chapter 22.

## 6. Debug, review, and package

Set a breakpoint in `addTitle` and test empty and non-empty input. Inspect the model after each action. Run tests, inspect the Git diff, and commit each coherent step. Build from the wrapper in a clean checkout. Document how to run it and what it does not yet save.

## Exercises

### Exercise 1: Why separate the model?

Why should `ReadingList` not depend on `JFrame`?

**Answer:** A UI-independent model is easier to test, reuse, and change. Business rules do not need a window or event loop.

### Exercise 2: Handle no selection

What should Remove do when `getSelectedIndex()` returns `-1`?

**Answer:** Show a helpful message and return without changing the model.

### Exercise 3: Persistence limitation

What happens to the in-memory list when the application closes?

**Answer:** It is lost. This version does not persist data; the user should be told clearly.

## Challenges

### Challenge 1: Add completion state

Change entries from plain strings to a `Book` model with title and completed state; display completed items clearly.

**Answer:** Create a `Book` class or record with a mutable completion field (or immutable update method). Keep UI formatting in a renderer, not in the stored title. Add tests for marking complete.

### Challenge 2: Add file persistence

Save and load the list using a simple, documented format. Handle missing and malformed files gracefully.

**Answer:** Use a data-access class separate from Swing. Save to a user data directory, not the installation folder; validate parsed data; handle `IOException` with safe user feedback and logs. Add tests using a temporary directory.

## Key takeaways

- Define requirements and separate model, view, and event coordination.
- Validate input in the model and give immediate UI feedback.
- Keep UI operations on the EDT and business rules independently testable.
- Use tests, debugger, Git diff, and a clean build to verify the result.
- Clearly document persistence, runtime, and packaging limitations.
