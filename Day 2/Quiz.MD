### **Day 2 Quizzes - Tkinter Crash Course**

---

### **Objective:**

The quizzes for Day 2 are designed to test learners' understanding of more advanced Tkinter concepts such as event handling, frames, dialogs, and the integration of these concepts into a complete project. These quizzes will help reinforce the key concepts learned on Day 2 and provide feedback to both the learners and the trainer.

---

### **Quiz Structure:**

The quiz consists of **multiple-choice questions** (MCQs), **true/false statements**, and **short-answer questions**. The quiz is divided into four sections, each corresponding to the key topics of Day 2.

---

### **Section 1: Event Handling**

**1. What does the `.bind()` method do in Tkinter?**

* A. It attaches an event to a widget
* B. It creates a new widget
* C. It updates the widget's text
* D. It removes an event from a widget

**2. Which of the following events can be bound to a widget?**

* A. `<Button-1>`
* B. `<KeyPress>`
* C. `<Enter>`
* D. All of the above

**3. True or False: The `event` parameter passed to a callback function contains information about the event, such as the mouse coordinates or key pressed.**

* A. True
* B. False

**4. What is the correct way to bind a key press event to change the label text to "Key Pressed!" when the "Enter" key is pressed?**

```python
window.bind("<________>", on_key_press)
```

* A. `KeyPress`
* B. `Enter`
* C. `Return`
* D. `KeyRelease`

---

### **Section 2: Frames and Layout Management**

**5. What is the primary purpose of using a `Frame` in Tkinter?**

* A. To add colors to a window
* B. To group multiple widgets together
* C. To create pop-up windows
* D. To handle events

**6. Which of the following layout managers in Tkinter is used for more flexible widget placement with rows and columns?**

* A. `pack()`
* B. `place()`
* C. `grid()`
* D. `frame()`

**7. True or False: You can use `pack()` and `grid()` layout managers in the same parent widget.**

* A. True
* B. False

**8. What is the default layout manager for widgets inside a `Frame`?**

* A. `pack()`
* B. `grid()`
* C. `place()`
* D. `frame()`

---

### **Section 3: Dialog Boxes and Message Boxes**

**9. What does the `messagebox.showinfo()` method do?**

* A. It opens a file dialog for file selection
* B. It shows an informational message box
* C. It opens a confirmation dialog
* D. It raises an error message

**10. Which of the following methods is used to open a file dialog for selecting a file in Tkinter?**

* A. `filedialog.asksaveasfilename()`
* B. `filedialog.askopenfilename()`
* C. `filedialog.askfile()`
* D. `filedialog.askfiledialog()`

**11. True or False: You can use the `messagebox.showwarning()` method to show a warning message box with a custom message.**

* A. True
* B. False

**12. What will the following code do?**

```python
file_path = filedialog.askopenfilename()
print(file_path)
```

* A. Open a file for editing
* B. Show a file dialog for the user to select a file and print the file path
* C. Display a message box with the file name
* D. Save the current file to the disk

---

### **Section 4: Final Project Integration**

**13. When creating a simple calculator app in Tkinter, which widgets would you need?**

* A. Label, Button, Entry
* B. Listbox, Button
* C. Text, Entry, RadioButton
* D. Scale, Entry

**14. Which layout manager would be best for a To-Do List app that displays multiple tasks in a list and allows you to add new tasks?**

* A. `pack()`
* B. `place()`
* C. `grid()`
* D. None of the above

**15. Which of the following would be the correct event binding for a button to trigger an action when clicked?**

* A. `button.bind("<Enter>", some_function)`
* B. `button.bind("<Button-1>", some_function)`
* C. `button.bind("<KeyPress>", some_function)`
* D. `button.bind("<Return>", some_function)`

---

### **Short Answer Questions**

**16. Explain how you would use the `.bind()` method to create a keyboard shortcut (e.g., pressing "Ctrl+S" to save a file).**

**17. Describe how you could use a `Frame` to create a simple form with multiple input fields (e.g., Name, Age, Address) and buttons to submit or reset the form.**

**18. Write a function to open a file dialog that allows the user to select a `.txt` file and print the selected file’s path.**

---

### **Answer Key**

#### **Section 1: Event Handling**

1. **A** - `.bind()` attaches an event to a widget.
2. **D** - All of the above can be bound to widgets.
3. **A** - True, the `event` object contains event data.
4. **C** - `Return` is the correct event to bind the "Enter" key.

#### **Section 2: Frames and Layout Management**

5. **B** - A `Frame` groups multiple widgets together.
6. **C** - `grid()` is used for flexible placement with rows and columns.
7. **B** - False, `pack()` and `grid()` cannot be mixed in the same parent widget.
8. **A** - `pack()` is the default layout manager.

#### **Section 3: Dialog Boxes and Message Boxes**

9. **B** - `messagebox.showinfo()` shows an informational message.
10. **B** - `filedialog.askopenfilename()` opens a file dialog.
11. **A** - True, `messagebox.showwarning()` shows a warning message.
12. **B** - It opens a file dialog and prints the file path.

#### **Section 4: Final Project Integration**

13. **A** - Label, Button, Entry would be needed for a calculator.
14. **C** - `grid()` would work best for a To-Do list app.
15. **B** - `<Button-1>` is used for button clicks.

---

#### **Short Answer Solutions:**

16. **Answer**: To create a keyboard shortcut for "Ctrl+S" using `.bind()`, you can bind the `Control-s` combination to a function like so:

    ```python
    window.bind("<Control-s>", save_file)
    ```

    In the `save_file()` function, you can implement the save functionality.

17. **Answer**: You could use a `Frame` to group input fields (`Entry` widgets) for Name, Age, and Address, with buttons for submitting or resetting the form. Example:

    ```python
    frame = tk.Frame(window)
    frame.pack()

    name_label = tk.Label(frame, text="Name:")
    name_label.grid(row=0, column=0)
    name_entry = tk.Entry(frame)
    name_entry.grid(row=0, column=1)

    age_label = tk.Label(frame, text="Age:")
    age_label.grid(row=1, column=0)
    age_entry = tk.Entry(frame)
    age_entry.grid(row=1, column=1)

    submit_button = tk.Button(frame, text="Submit", command=submit_form)
    submit_button.grid(row=2, columnspan=2)
    ```

18. **Answer**: To open a file dialog and select a `.txt` file:

    ```python
    def open_file():
        file_path = filedialog.askopenfilename(filetypes=[("Text Files", "*.txt")])
        print(f"Selected file: {file_path}")
    ```

---

This **Day 2 Quiz** will help learners test their understanding of event handling, frames, dialogs, and final project concepts. It provides a combination of multiple-choice and short-answer questions to assess their theoretical knowledge as well as their ability to apply what they have learned.
