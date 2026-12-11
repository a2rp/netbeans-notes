# Chapter 26: Swing GUI Builder and Forms

Swing is Java's desktop UI toolkit. NetBeans includes a GUI Builder for creating forms visually and generating Swing layout code. The visual editor helps arrange components, but understanding the generated Java is essential for behavior, accessibility, and troubleshooting.

## 1. Create a form

In a Java project, use the New File wizard to create a Swing JFrame Form (wording may vary). NetBeans creates a Java source file and a form metadata file. The visual Design view lets you add components such as labels, text fields, buttons, and panels. Switch between Design and Source to understand the generated structure.

Do not edit guarded/generated sections unless you understand how the form editor manages them. Put application logic in your own methods and event handlers.

## 2. Add components and name them

Use clear variable names such as `nameField`, `greetingLabel`, and `submitButton`. Component names matter when reading event code and tests. Avoid vague names like `jButton1` in application logic.

A simple button action might be:

```java
private void submitButtonActionPerformed(java.awt.event.ActionEvent evt) {
    String name = nameField.getText().trim();
    if (name.isEmpty()) {
        greetingLabel.setText("Enter your name first.");
        return;
    }
    greetingLabel.setText("Hello, " + name + "!");
}
```

The GUI Builder can create an event handler from the component's Events properties. Keep handlers short; move non-UI business rules into separate classes or methods.

## 3. Layout and resizing

Swing layouts position components. The GUI Builder commonly uses GroupLayout. Avoid absolute pixel coordinates because they break when text, fonts, language, or window size changes. Use layout groups, spacing, and resize behavior, then preview or run the form at different sizes.

Group related controls in panels. Align labels and fields consistently. Give text fields a useful preferred width and ensure buttons remain visible when the window is resized.

## 4. Swing's Event Dispatch Thread

Swing UI creation and updates should occur on the Event Dispatch Thread (EDT). A standard entry point can start the UI like this:

```java
public static void main(String[] args) {
    javax.swing.SwingUtilities.invokeLater(() -> {
        new MainFrame().setVisible(true);
    });
}
```

Long-running work should not run on the EDT because it freezes the interface. Use an appropriate background worker such as `SwingWorker`, then update components on the EDT when the work completes.

## 5. Accessibility and usability

Provide labels for fields, meaningful button text, keyboard focus order, clear error messages, and sufficient contrast. Do not communicate status by color alone. Set accessible names/descriptions where helpful and test with keyboard navigation. A form that works only with a mouse is incomplete.

## Exercises

### Exercise 1: Improve a component name

What is clearer than `jTextField1` for a field that accepts a person's email?

**Answer:** `emailField` or `emailAddressField`.

### Exercise 2: Keep the interface responsive

Why should a slow network request not run inside a Swing button handler on the EDT?

**Answer:** It blocks the EDT, so painting and input events stop until the request finishes. Run the work in a background worker and update the UI when it completes.

### Exercise 3: Layout choice

Why is absolute positioning fragile for a form?

**Answer:** Component sizes and text vary with font, localization, platform, and window resizing; fixed coordinates can overlap or clip controls.

## Challenges

### Challenge 1: Build a greeting form

Create a form with a name field, button, and result label. Empty input should show a helpful message; non-empty input should show a greeting.

**Answer:** Use the action handler example above. Add a label associated with the field and test empty, whitespace-only, and ordinary names.

### Challenge 2: Add a background task

Add a button that simulates a slow operation without freezing the window.

**Answer:** Use `SwingWorker` and disable the button while work is running. Example shape:

```java
new javax.swing.SwingWorker<String, Void>() {
    @Override protected String doInBackground() throws Exception {
        Thread.sleep(1000); // simulation only
        return "Finished";
    }
    @Override protected void done() {
        try { statusLabel.setText(get()); }
        catch (Exception ex) { statusLabel.setText("Operation failed"); }
        runButton.setEnabled(true);
    }
}.execute();
```

Real code should report/log the exception appropriately and restore the button if setup fails.

## Key takeaways

- The GUI Builder creates forms, but generated source still needs to be understood.
- Use meaningful component names, layout managers, and short event handlers.
- Create/update Swing UI on the EDT; move slow work to a background worker.
- Test resizing, keyboard use, labels, and error states.
- Keep business logic separate from visual form code.

## Further reading

- [Swing tutorial: Creating a GUI with Swing](https://docs.oracle.com/javase/tutorial/uiswing/)
- [Swing concurrency](https://docs.oracle.com/javase/tutorial/uiswing/concurrency/)
- [Apache NetBeans GUI Builder](https://netbeans.apache.org/front/main/help/)
