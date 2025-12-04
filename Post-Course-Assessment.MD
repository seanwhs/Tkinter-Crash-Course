### **Post-Course Assessment - Tkinter Crash Course**

---

### **Objective:**

The **Post-Course Assessment** is designed to evaluate the learners' understanding of Tkinter and their ability to apply the concepts covered in the **Tkinter Crash Course**. This assessment will test learners on key topics such as event handling, widgets, layout management, dialog boxes, and final project integration. It will include **multiple-choice questions (MCQs)**, **true/false questions**, **short-answer questions**, and **coding tasks** to assess both theoretical knowledge and practical skills.

---

### **Assessment Structure:**

The assessment is divided into four sections:

1. **Conceptual Knowledge** (MCQs and True/False)
2. **Practical Application** (Short-answer and Coding Tasks)
3. **Final Project Integration** (Coding and Problem-Solving)

---

### **Section 1: Conceptual Knowledge**

**1. Which Tkinter widget is used to display a simple text label?**

* A. `Button`
* B. `Label`
* C. `Entry`
* D. `Text`

**2. What is the purpose of the `.bind()` method in Tkinter?**

* A. To attach an event to a widget
* B. To change the text of a widget
* C. To create a new widget
* D. To open a new window

**3. True or False: The `grid()` layout manager in Tkinter is used for placing widgets in a specific row and column.**

* A. True
* B. False

**4. Which of the following methods is used to open a file dialog for selecting a file in Tkinter?**

* A. `filedialog.askopenfilename()`
* B. `filedialog.askfile()`
* C. `filedialog.open()`
* D. `filedialog.openfile()`

**5. True or False: Tkinter widgets can only be arranged using the `pack()` layout manager.**

* A. True
* B. False

**6. Which method is used to create a message box that shows an error message in Tkinter?**

* A. `messagebox.showinfo()`
* B. `messagebox.showwarning()`
* C. `messagebox.showerror()`
* D. `messagebox.showquestion()`

**7. In Tkinter, which event is used to trigger an action when a button is clicked?**

* A. `<Button-1>`
* B. `<Click>`
* C. `<Enter>`
* D. `<KeyPress>`

---

### **Section 2: Practical Application**

**8. True or False: In Tkinter, frames are used to group multiple widgets and organize them within a window.**

* A. True
* B. False

**9. What is the default layout manager for widgets within a `Frame` in Tkinter?**

* A. `grid()`
* B. `pack()`
* C. `place()`
* D. `frame()`

**10. Write a function to change the text of a label when a button is clicked. The function should change the label to "Button Clicked!"**

**11. Explain how the `mainloop()` function works in Tkinter.**

---

### **Section 3: Coding Tasks**

**12. Write a Python program using Tkinter that creates a simple **calculator** with buttons for digits (0-9), and operations (+, -, *, /). The program should take input from the user and display the result when the "=" button is pressed.**

**13. Write a Python program using Tkinter that displays a list of items in a `Listbox` and allows the user to add an item to the list by typing it into an `Entry` widget and clicking an "Add" button. The program should also allow the user to remove an item by selecting it and clicking a "Remove" button.**

**14. Write a program using Tkinter that creates a simple **To-Do List** application. The application should allow the user to:

* Add tasks to a list.
* Remove tasks from the list.
* Mark tasks as completed (e.g., by changing the text color).**

---

### **Section 4: Final Project Integration**

**15. Imagine you need to create a basic **Currency Converter** app using Tkinter. The app should:

* Allow the user to enter an amount in one currency (e.g., USD).
* Allow the user to select the currency they want to convert to (e.g., EUR, GBP).
* Display the converted amount when the user clicks a "Convert" button.**

Write the Python code for this app, using a hardcoded exchange rate (e.g., 1 USD = 0.85 EUR).

---

### **Answer Key**

#### **Section 1: Conceptual Knowledge**

1. **B** - `Label` is used to display simple text.
2. **A** - `.bind()` is used to attach events to widgets.
3. **A** - True, `grid()` places widgets in specific rows and columns.
4. **A** - `filedialog.askopenfilename()` is used to open a file dialog.
5. **B** - False, Tkinter supports multiple layout managers (e.g., `pack()`, `grid()`, `place()`).
6. **C** - `messagebox.showerror()` is used to show error messages.
7. **A** - `<Button-1>` triggers an action when a button is clicked.

#### **Section 2: Practical Application**

8. **A** - True, frames are used for grouping widgets.
9. **B** - `pack()` is the default layout manager.
10. **Example Answer**:

    ```python
    def change_label():
        label.config(text="Button Clicked!")
    ```
11. **Answer**:
    `mainloop()` is the method that starts the Tkinter event loop, allowing the application to wait for events (like button clicks) and respond accordingly. Without it, the application would close immediately after launching.

#### **Section 3: Coding Tasks**

12. **Calculator Example Code**:

    ```python
    import tkinter as tk

    def on_click(button_text):
        current = entry.get()
        entry.delete(0, tk.END)
        entry.insert(tk.END, current + button_text)

    def calculate():
        try:
            result = eval(entry.get())
            entry.delete(0, tk.END)
            entry.insert(tk.END, result)
        except:
            entry.delete(0, tk.END)
            entry.insert(tk.END, "Error")

    window = tk.Tk()
    window.title("Simple Calculator")

    entry = tk.Entry(window, width=20)
    entry.grid(row=0, column=0, columnspan=4)

    buttons = [
        '7', '8', '9', '/',
        '4', '5', '6', '*',
        '1', '2', '3', '-',
        '0', '.', '=', '+'
    ]

    for i, button_text in enumerate(buttons):
        row = 1 + i // 4
        col = i % 4
        if button_text == "=":
            button = tk.Button(window, text=button_text, command=calculate)
        else:
            button = tk.Button(window, text=button_text, command=lambda button_text=button_text: on_click(button_text))
        button.grid(row=row, column=col, sticky="nsew", ipadx=20, ipady=20)

    window.mainloop()
    ```

13. **Listbox and Add/Remove Example Code**:

    ```python
    import tkinter as tk

    def add_item():
        item = entry.get()
        listbox.insert(tk.END, item)
        entry.delete(0, tk.END)

    def remove_item():
        selected = listbox.curselection()
        listbox.delete(selected)

    window = tk.Tk()
    window.title("Listbox Example")

    entry = tk.Entry(window)
    entry.pack()

    add_button = tk.Button(window, text="Add", command=add_item)
    add_button.pack()

    remove_button = tk.Button(window, text="Remove", command=remove_item)
    remove_button.pack()

    listbox = tk.Listbox(window)
    listbox.pack()

    window.mainloop()
    ```

14. **To-Do List Example Code**:

    ```python
    import tkinter as tk

    def add_task():
        task = entry.get()
        if task:
            listbox.insert(tk.END, task)
        entry.delete(0, tk.END)

    def remove_task():
        selected = listbox.curselection()
        listbox.delete(selected)

    def mark_completed():
        selected = listbox.curselection()
        task = listbox.get(selected)
        listbox.delete(selected)
        listbox.insert(tk.END, task + " (Completed)")

    window = tk.Tk()
    window.title("To-Do List")

    entry = tk.Entry(window)
    entry.pack()

    add_button = tk.Button(window, text="Add Task", command=add_task)
    add_button.pack()

    remove_button = tk.Button(window, text="Remove Task", command=remove_task)
    remove_button.pack()

    complete_button = tk.Button(window, text="Mark as Completed", command=mark_completed)
    complete_button.pack()

    listbox = tk.Listbox(window)
    listbox.pack()

    window.mainloop()
    ```

#### **Section 4: Final Project Integration**

15. **


Currency Converter Example Code**:
```python
import tkinter as tk

````
def convert_currency():
    usd_amount = float(entry.get())
    eur_amount = usd_amount * 0.85  # Example exchange rate
    result_label.config(text=f"{usd_amount} USD = {eur_amount} EUR")

window = tk.Tk()
window.title("Currency Converter")

entry = tk.Entry(window)
entry.pack()

convert_button = tk.Button(window, text="Convert", command=convert_currency)
convert_button.pack()

result_label = tk.Label(window, text="0 USD = 0 EUR")
result_label.pack()

window.mainloop()
```
````

---

### **Conclusion:**

The **Post-Course Assessment** will evaluate learners' understanding of key Tkinter concepts, such as widgets, layout management, event handling, and integrating a GUI-based project. The coding tasks will assess practical skills, while the conceptual questions ensure a solid theoretical foundation. This assessment provides a comprehensive review of the course content and will help learners identify areas for further improvement.
