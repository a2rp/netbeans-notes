# Chapter 28: JavaFX Projects and Scene Builder

JavaFX is a toolkit for building Java desktop interfaces with controls, layouts, CSS, animation, and FXML. It is distributed separately from the JDK, so projects must declare the JavaFX modules they use. A build tool such as Maven or Gradle is usually the simplest way to resolve platform-specific JavaFX libraries. NetBeans can edit and run such projects when its Java and build support is configured.

## 1. JavaFX application structure

A JavaFX application extends `Application`. The runtime calls `start` with a primary stage:

```java
import javafx.application.Application;
import javafx.scene.Scene;
import javafx.scene.control.Label;
import javafx.scene.layout.StackPane;
import javafx.stage.Stage;

public class HelloFx extends Application {
    @Override
    public void start(Stage stage) {
        var root = new StackPane(new Label("Hello, JavaFX"));
        stage.setScene(new Scene(root, 400, 250));
        stage.setTitle("First JavaFX window");
        stage.show();
    }
}
```

`Stage` is a top-level window, `Scene` holds the content, and nodes such as labels and layout panes form the scene graph. In real projects, manage JavaFX dependencies through the build file instead of copying JARs manually.

## 2. Configure Maven or Gradle

OpenJFX's official getting-started guide shows Maven and Gradle setups. Declare only modules you need, commonly `javafx.controls`; add `javafx.fxml` when loading FXML. The build tool resolves transitive and platform-specific artifacts. Versions change, so consult the current OpenJFX guide instead of copying a stale version number from an old tutorial.

After editing `pom.xml` or `build.gradle`, reload/synchronize the project in NetBeans. Run the official JavaFX task or configured application task from the IDE or wrapper. If launch fails, compare the build JDK and JavaFX version, and inspect the exact plugin output.

## 3. FXML and Scene Builder

FXML is an XML format for describing a JavaFX scene. Scene Builder is a visual editor that can help place controls and set properties. A controller connects FXML elements to Java methods:

```java
@FXML private TextField nameField;
@FXML private Label resultLabel;

@FXML
private void greet() {
    String name = nameField.getText().trim();
    resultLabel.setText(name.isEmpty() ? "Enter a name" : "Hello, " + name);
}
```

FXML references and controller fields must match exactly. Keep the controller focused on UI coordination; put reusable business rules in ordinary Java classes. Scene Builder integration may require a separate installation or plugin, depending on your environment.

## 4. Layout, CSS, and responsiveness

Use layout panes such as `VBox`, `HBox`, `BorderPane`, and `GridPane` rather than fixed coordinates. Apply CSS for visual styling, and keep presentation separate from domain logic. Test resizing, keyboard navigation, long labels, and alternate display scaling.

## 5. JavaFX thread and background tasks

JavaFX UI updates belong on the JavaFX Application Thread. Long-running network or database work should run in a background `Task` or service; update controls in the completion handler. Blocking the UI thread makes the window appear frozen.

## 6. Common problems

- **`package javafx... does not exist`:** dependencies/modules are missing or project sync failed.
- **Runtime module errors:** check JavaFX modules, module path, and launch plugin configuration.
- **FXML load error:** check resource path, controller name, `fx:id`, and `@FXML` access.
- **Scene Builder not opening:** verify installation and IDE integration settings; the editor can still be edited as text.
- **Works on one OS only:** let the build system resolve platform-specific JavaFX artifacts and test packaging on target systems.

## Exercises

### Exercise 1: Name the JavaFX parts

What roles do `Stage`, `Scene`, and `Node` play?

**Answer:** A Stage is a top-level window, a Scene contains the displayed scene graph, and Nodes are visual or structural elements in that graph.

### Exercise 2: Choose a module

You use JavaFX controls and load an FXML file. Which modules are commonly required?

**Answer:** `javafx.controls` and `javafx.fxml` (the exact dependency configuration depends on the build setup).

### Exercise 3: Diagnose a frozen UI

A button handler performs a 20-second HTTP request on the JavaFX Application Thread. What should change?

**Answer:** Move the request to a background `Task` or service and update the UI from the completion callbacks on the JavaFX thread.

## Challenges

### Challenge 1: Build a greeting screen

Create a JavaFX scene with a text field, button, and label. Clicking the button displays a greeting or asks for input.

**Answer:** Use `TextField`, `Button`, and `Label` in a `VBox`; the button action reads and trims the text, then sets the label. Test both empty and non-empty input.

### Challenge 2: Separate an FXML controller

Move greeting string construction into a normal Java class, then call it from the controller.

**Answer:** For example, create `Greeter.greeting(String name)` and unit-test it separately. The controller reads the field, calls `Greeter`, and updates the label. This separates behavior from FXML wiring.

## Key takeaways

- JavaFX is a separate component and needs declared dependencies.
- Use current OpenJFX setup guidance and build-managed platform artifacts.
- FXML describes a scene; controllers coordinate UI actions.
- Layout panes adapt better than fixed coordinates.
- Keep long tasks off the JavaFX Application Thread.

## Further reading

- [OpenJFX: Getting Started](https://openjfx.io/openjfx-docs/)
- [OpenJFX Maven instructions](https://openjfx.io/openjfx-docs/#maven)
- [OpenJFX Gradle instructions](https://openjfx.io/openjfx-docs/#gradle)
