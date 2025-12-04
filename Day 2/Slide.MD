### **Day 2 Slides - Tkinter Crash Course**

---

### **Slide 1: Day 2 Overview**

---

#### **Welcome to Day 2**

* **Topics Covered Today**:

  1. Event Handling & Callbacks
  2. Frames & Containers for Complex Layouts
  3. Dialogs & Message Boxes
  4. Final Project: Building a Complete Tkinter Application

---

### **Slide 2: Event Handling & Callbacks**

---

#### **Event Handling in Tkinter**

* **What is an Event?**

  * A change in state triggered by user actions (click, keypress, etc.)
* **Binding Events to Widgets**:

  * Use `.bind()` to link events to widgets.
  * Example: Binding a mouse click to a function.

```python
button = tk.Button(window, text="Click Me")
button.bind("<Button-1>", on_click)
```

* **Callback Functions**:

  * Functions that are executed when an event occurs.
  * Example: A button that changes text when clicked.

---

### **Slide 3: Event Binding Examples**

---

#### **Binding Events to Widgets**

* **Mouse Click Event**:

  ```python
  def on_click(event):
      label.config(text="Button clicked!")

  button = tk.Button(window, text="Click Me")
  button.bind("<Button-1>", on_click)
  ```

* **Keyboard Event**:

  ```python
  def on_keypress(event):
      label.config(text=f"Key pressed: {event.keysym}")

  window.bind("<KeyPress>", on_keypress)
  ```

* **Use `.bind()` for custom actions** based on user input.

---

### **Slide 4: Frames & Containers**

---

#### **What is a Frame in Tkinter?**

* **Frames** are containers that group multiple widgets together.
* Frames help organize complex layouts by separating sections of the UI.

#### **Using Frames for Layout**:

* Create frames within your window and place widgets inside them.

* Example:

  ```python
  frame = tk.Frame(window)
  label = tk.Label(frame, text="Inside Frame")
  label.pack()
  frame.pack()
  ```

* Frames help to make the GUI modular and easier to manage.

---

### **Slide 5: Canvas Widget**

---

#### **Canvas Widget**

* A widget for drawing shapes and displaying custom graphics.
* **Useful for**:

  * Drawing lines, rectangles, and circles.
  * Displaying images.
  * Creating interactive diagrams.

```python
canvas = tk.Canvas(window, width=400, height=300)
canvas.create_rectangle(50, 50, 150, 150, fill="blue")
canvas.pack()
```

---

### **Slide 6: Dialogs & Message Boxes**

---

#### **Message Boxes in Tkinter**

* Tkinter provides **messageboxes** to show alerts, warnings, errors, and informational messages.
* **Common MessageBox Functions**:

  * `showinfo()`: Info message box.
  * `showwarning()`: Warning message box.
  * `showerror()`: Error message box.

```python
import tkinter.messagebox as messagebox
messagebox.showinfo("Info", "This is an information message!")
```

#### **File Dialogs**

* Use `filedialog` to open and save files with a GUI.
* Common functions:

  * `askopenfilename()`: Open a file.
  * `asksaveasfilename()`: Save a file.

```python
from tkinter import filedialog
file_path = filedialog.askopenfilename()
```

---

### **Slide 7: Final Project**

---

#### **Building a Complete Application**

* **Apply Everything Learned**:

  * Combine widgets, event handling, and layouts.
  * Create interactive features in your final project.

#### **Project Ideas**:

* **To-Do List App**: Add, remove, and display tasks.
* **Simple Calculator**: Perform basic arithmetic operations.
* **Currency Converter**: Convert between currencies.

#### **Goal**: Build a functional app using Tkinter features from both Day 1 and Day 2.

---

### **Slide 8: Final Project Walkthrough**

---

#### **Project Example: To-Do List App**

1. **Create the Window**:

   * Set up the main window.
2. **Add Widgets**:

   * Entry widget for task input.
   * Listbox for displaying tasks.
   * Buttons to add and remove tasks.
3. **Implement Event Handling**:

   * Add a button to handle adding/removing tasks.

---

### **Slide 9: Further Learning & Next Steps**

---

#### **Next Steps After Course**:

* **Explore Tkinter Theming** with the `ttk` module.
* Learn to add **Menus and Toolbars** to apps.
* Dive into **Advanced Projects** like:

  * **Text editors**.
  * **Database-connected apps**.
  * **Games with Tkinter**.

#### **Resources**:

* **Official Tkinter Documentation**: [Python Tkinter Documentation](https://docs.python.org/3/library/tkinter.html)
* **Tutorials**:

  * Real Python: [Python GUI with Tkinter](https://realpython.com/python-gui-tkinter/)
  * TkDocs: [TkDocs Tutorial](https://tkdocs.com/tutorial/)
* **Books**:

  * *Python GUI Programming with Tkinter* by Alan D. Moore.

---

### **Slide 10: Conclusion**

---

#### **Congratulations!**

You’ve completed the **Tkinter Crash Course**.

* **Review**:

  * Tkinter basics: Widgets, layout, and window management.
  * Intermediate topics: Event handling, frames, and dialogs.
* You now have the tools to build functional desktop applications!

**Keep practicing** and build more advanced Tkinter projects!

---

**End of Day 2** 🎉
