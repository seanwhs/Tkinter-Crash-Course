### **Day 1 Lab - Tkinter Crash Course**

---

### **Lab Overview**

The Day 1 Lab is designed to provide hands-on practice with Tkinter, reinforcing the concepts covered in the sessions: creating windows, working with widgets, and using layout management. Learners will implement a small Tkinter-based project where they can experiment with what they've learned.

---

### **Lab Objective**

By the end of this lab, learners will:

* Apply basic Tkinter concepts in a real project.
* Create an interactive Tkinter application using widgets like `Label`, `Entry`, and `Button`.
* Experiment with layout management using `pack()`, `grid()`, and `place()`.
* Troubleshoot and debug Tkinter code independently.

---

### **Lab Project Options**

#### **Option 1: Greeting App**

**Objective**: Create a Tkinter application that asks the user for their name and displays a personalized greeting.

**Steps**:

1. **Create the main window**:

   * Set the window title and size.
2. **Add a Label widget** to prompt the user to enter their name.
3. **Add an Entry widget** where the user can type their name.
4. **Add a Button widget** that, when clicked, updates the label to show "Hello, [Name]!" where `[Name]` is what the user entered.
5. **Experiment with layout**:

   * Use `pack()`, `grid()`, or `place()` to organize the widgets.

**Bonus Challenges**:

* Add a reset button that clears the input field and restores the label to its original prompt.
* Change the background color of the window when the user submits their name.

---

#### **Option 2: Simple Calculator**

**Objective**: Create a basic calculator using Tkinter that performs simple arithmetic (addition, subtraction, multiplication, and division).

**Steps**:

1. **Create the main window**:

   * Set the window title and size.
2. **Add a Label widget** to display the current operation or result.
3. **Add Button widgets** for digits (0-9) and operators (+, -, *, /).
4. **Handle Button clicks**: Create functions to perform arithmetic and update the display label with the result.
5. **Add a "Clear" button** to reset the calculator.

**Bonus Challenges**:

* Use `grid()` to arrange the buttons in a calculator layout (like a 4x4 grid).
* Add a feature to handle decimal points for float arithmetic.
* Add parentheses functionality for more complex operations.

---

#### **Option 3: To-Do List App**

**Objective**: Create a To-Do list app that allows users to add, remove, and view tasks.

**Steps**:

1. **Create the main window**:

   * Set the window title and size.
2. **Add a Label widget** to prompt the user to input a task.
3. **Add an Entry widget** where the user can type a new task.
4. **Add a Button widget** to add the entered task to a Listbox widget.
5. **Add a Remove Button**: When a task is selected in the Listbox, the user should be able to remove it.
6. **Add Layout**:

   * Use `pack()` or `grid()` to organize the widgets.

**Bonus Challenges**:

* Add a feature to mark tasks as completed.
* Add a Scrollbar to the Listbox to handle long lists of tasks.
* Add a "Clear All" button to remove all tasks from the Listbox.

---

#### **Option 4: Temperature Converter**

**Objective**: Build a Tkinter application that converts temperatures between Celsius and Fahrenheit.

**Steps**:

1. **Create the main window**:

   * Set the window title and size.
2. **Add Entry widgets** for inputting a temperature in either Celsius or Fahrenheit.
3. **Add Radio Buttons** to let the user choose the direction of conversion (Celsius to Fahrenheit or vice versa).
4. **Add Button widgets** to perform the conversion when clicked.
5. **Display the result** in a Label widget.

**Bonus Challenges**:

* Add input validation to ensure that the user enters a valid number.
* Add a reset button to clear the input fields and results.

---

### **Lab Instructions for Learners**

1. **Choose a Project**: Select one of the four lab projects to work on. You can add more complexity later if you finish early.
2. **Start Simple**: Focus on getting the basic functionality working first. For example, for the Greeting App, just display the user's name after clicking the button before worrying about layout or color changes.
3. **Experiment with Layouts**: Use `pack()`, `grid()`, and `place()` to try different ways of organizing your widgets. There’s no right or wrong choice — just see what works best for your app.
4. **Ask Questions**: If you get stuck, don’t hesitate to ask your trainer for help.
5. **Finish Early?**: Try adding a bonus feature or additional functionality to your app to make it more complex (e.g., adding extra buttons, changing colors, adding more interactivity).
6. **Test Your Code**: Make sure the app works as expected by interacting with it after each step you complete.

---

### **Trainer’s Role in the Lab**

* **Support Learners**: Walk around the room, helping learners when they encounter problems. Be ready to assist with widget placement, debugging, or understanding event handling.

* **Encourage Experimentation**: If learners finish the basic app quickly, encourage them to explore additional features or use different widgets to improve the app.

* **Ask Questions**: While supporting learners, ask questions like:

  * “What happens when you change the layout manager?”
  * “How could you make the interface more user-friendly?”
  * “How would you modify the program if you wanted to handle errors like invalid input?”

* **Provide Guidance**: If learners are stuck on a specific concept (e.g., layout management or event handling), offer a brief refresher of that concept before they continue.

* **Ensure Progress**: Make sure that all learners are progressing and completing the key parts of the project before moving on to the next challenge.

---

### **Lab Example Walkthrough**

**Project Example: Greeting App**

Here’s a quick walkthrough of how you can guide learners through building the Greeting App:

1. **Create the main window**:

   * Teach learners how to create a basic window using `Tk()`.
   * Show them how to set the window size with `geometry()` and give it a title with `title()`.

   ```python
   import tkinter as tk

   window = tk.Tk()
   window.title("Greeting App")
   window.geometry("400x300")
   ```

2. **Add a Label widget**:

   * Explain how the `Label` widget is used to display text.
   * Have learners create a label prompting for input.

   ```python
   label = tk.Label(window, text="Enter your name:")
   label.pack()
   ```

3. **Add an Entry widget**:

   * Explain that `Entry` allows users to type text.
   * Show learners how to create an entry field.

   ```python
   entry = tk.Entry(window)
   entry.pack()
   ```

4. **Add a Button widget**:

   * Explain that the `Button` widget is used to trigger an action when clicked.
   * Show learners how to create a button that will trigger a function to display a greeting when clicked.

   ```python
   def greet_user():
       name = entry.get()
       label.config(text=f"Hello, {name}!")

   button = tk.Button(window, text="Say Hello", command=greet_user)
   button.pack()
   ```

5. **Final Code**:

   * Walk learners through the full code to create the app.

   ```python
   import tkinter as tk

   def greet_user():
       name = entry.get()
       label.config(text=f"Hello, {name}!")

   window = tk.Tk()
   window.title("Greeting App")
   window.geometry("400x300")

   label = tk.Label(window, text="Enter your name:")
   label.pack()

   entry = tk.Entry(window)
   entry.pack()

   button = tk.Button(window, text="Say Hello", command=greet_user)
   button.pack()

   window.mainloop()
   ```

---

### **Wrap-Up**

At the end of the lab:

* Ask learners to **share** their applications and discuss any challenges they faced.
* **Provide feedback** on their code and design choices.
* **Discuss potential improvements** (e.g., adding more widgets, improving layout, or implementing additional features).

By the end of the lab, learners should feel confident in their ability to create basic Tkinter applications and understand how to structure simple interactive GUI programs in Python.
