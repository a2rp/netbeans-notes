# Chapter 27: Swing Layouts, Events, and Accessibility

Swing applications combine components, layout managers, and event listeners. A polished interface needs more than correct coordinates: it should resize sensibly, respond to input without freezing, and remain usable with a keyboard and assistive technology.

## 1. Layout managers

Swing layout managers calculate component positions. Common options include:

- `BorderLayout` for a central area with north/south/east/west regions;
- `FlowLayout` for a simple row that wraps;
- `GridLayout` for equal-sized cells;
- `BoxLayout` for a horizontal or vertical sequence;
- `GridBagLayout` for flexible grid constraints.

Example:

```java
JPanel form = new JPanel(new java.awt.GridLayout(0, 2, 8, 8));
form.add(new JLabel("Name:"));
form.add(new JTextField(20));
form.add(new JLabel("Email:"));
form.add(new JTextField(20));
```

For more complex forms, use nested panels or the NetBeans GUI Builder. Choose a layout based on relationships between controls, then resize the window to test it.

## 2. Events and listeners

An event represents an interaction such as a button click or text change. A listener handles that event:

```java
submitButton.addActionListener(event -> {
    String name = nameField.getText().trim();
    statusLabel.setText(name.isEmpty() ? "Name is required" : "Hello, " + name);
});
```

Keep the listener short. Validate inputs, call a service or model method, and update the view. Avoid putting database work or long calculations directly in the listener; Swing event handlers run on the EDT.

## 3. Model, view, and controller separation

Even a small desktop application benefits from separating responsibilities:

- **Model:** data and business rules;
- **View:** Swing components and presentation;
- **Controller/handler:** translates user action into model operations and updates the view.

For example, a temperature conversion function should be testable without opening a JFrame. The UI can call it and display the result. This makes correctness easier to test and the screen easier to redesign.

## 4. Validation and feedback

Validate at the boundary where user input enters the program. Show what needs correction and keep the entered value so the user can fix it. Do not rely only on color; use text, icons, and accessible descriptions. Prevent invalid actions when possible, but still validate in the model because other code can call it.

## 5. Accessibility and keyboard use

Associate labels with controls, use descriptive text, preserve a logical focus order, and provide keyboard shortcuts only when discoverable and non-conflicting. Test Tab/Shift+Tab, Enter, Escape, and menu navigation. Avoid controls that require precise dragging when a keyboard alternative is possible.

Use accessible names/descriptions for controls whose purpose is not obvious. Test with the platform's accessibility tools where available. Accessibility APIs and assistive technology support can vary by operating system.

## 6. Keep the UI responsive

All component updates belong on the EDT. Short event handlers are fine; long network, file, or database operations belong in a worker thread. When background work completes, publish a clear success or failure state and let the user retry safely.

## Exercises

### Exercise 1: Choose a layout

You need a label and a text field aligned in rows. Name one reasonable layout approach.

**Answer:** A two-column `GridLayout` for a simple form, or `GridBagLayout`/nested panels for more flexible sizing. The NetBeans GUI Builder can also arrange these relationships using its generated layout.

### Exercise 2: Spot the freeze

A button handler downloads a file synchronously. What user-visible problem can occur?

**Answer:** The EDT is blocked, so the UI stops repainting and responding. Move the download to a background worker and update the interface on completion.

### Exercise 3: Validate twice

Why validate input in both the view and model?

**Answer:** The view provides immediate helpful feedback, while the model protects business rules for every caller, including tests, other screens, and non-UI code.

## Challenges

### Challenge 1: Add keyboard-friendly validation

Build a small form that validates a required name and displays both an error message and a visible focus on the field.

**Answer:** Trim the field text; when empty, set an error label, request focus on the field, and optionally set a tooltip/accessibility description. When valid, clear the error and proceed. Do not communicate the error only by changing the field's color.

### Challenge 2: Separate conversion logic

Write a Celsius-to-Fahrenheit method and connect it to a button without putting the formula directly into the layout code.

**Answer:**

```java
static double toFahrenheit(double celsius) {
    return celsius * 9.0 / 5.0 + 32.0;
}
```

The event handler parses input, calls `toFahrenheit`, and displays the result. Unit-test the method independently; handle invalid numeric input in the UI.

## Key takeaways

- Layout managers adapt components to content and window size.
- Listeners should coordinate UI actions, not contain long-running work.
- Separate business logic from Swing components.
- Support keyboard use and accessible feedback.
- Validate input in the view for guidance and in the model for correctness.

## Further reading

- [Oracle Swing layout manager tutorial](https://docs.oracle.com/javase/tutorial/uiswing/layout/)
- [Oracle Swing event listener tutorial](https://docs.oracle.com/javase/tutorial/uiswing/events/)
- [Swing accessibility](https://docs.oracle.com/javase/tutorial/uiswing/misc/access.html)
