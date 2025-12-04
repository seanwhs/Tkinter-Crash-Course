### **Day 2 Lab - Tkinter Crash Course**

---

### **Objective:**

The goal of this lab session is to give learners practical, hands-on experience working with **event handling**, **frames**, **dialog boxes**, and **building a complete project** in Tkinter. Learners will complete a series of exercises, culminating in the development of a simple Tkinter application. The lab is structured to reinforce the concepts introduced in Day 2 of the course.

---

### **Lab Overview:**

| **Time**              | **Activity**                                       | **Objective**                                                               |
| --------------------- | -------------------------------------------------- | --------------------------------------------------------------------------- |
| **1:00 PM - 1:10 PM** | **Introduction to the Lab**                        | Brief explanation of the lab tasks and what to expect.                      |
| **1:10 PM - 1:40 PM** | **Exercise 1: Event Handling**                     | Implement event handling for user interactions (mouse clicks, key presses). |
| **1:40 PM - 2:10 PM** | **Exercise 2: Working with Frames and Containers** | Organize widgets using frames and layout management.                        |
| **2:10 PM - 2:40 PM** | **Exercise 3: Dialog Boxes and Message Boxes**     | Work with message boxes and file dialogs for user interaction.              |
| **2:40 PM - 3:30 PM** | **Exercise 4: Final Project Development**          | Start building a final project that integrates all concepts.                |
| **3:30 PM - 4:00 PM** | **Lab Wrap-Up and Project Showcases**              | Wrap up the lab and let learners showcase their work.                       |

---

### **Lab Breakdown**

---

#### **1:00 PM - 1:10 PM: Introduction to the Lab**

* **Trainer’s Notes:**

  * Introduce the lab objectives: Event Handling, Frames, Dialog Boxes, and Final Project.
  * Explain that this lab will provide learners with an opportunity to apply all the concepts from Day 2.
  * Mention that they will work on individual exercises, but there will be time to ask questions and troubleshoot as needed.
  * Encourage learners to experiment and try new features beyond the requirements if time permits.

---

#### **1:10 PM - 1:40 PM: Exercise 1 - Event Handling**

* **Objective**: Implement event handling for user interactions (mouse clicks, key presses).

##### **Instructions**:

1. **Create a simple window** with a button and a label.
2. **Bind the button click event** to a function that changes the text of the label.
3. **Add a keyboard event handler** to change the label’s text when the "Enter" key is pressed.

##### **Exercise Tasks**:

* Create a window with a button that, when clicked, changes the label text to "Button Clicked!".
* Bind a key press event (e.g., the "Enter" key) to change the label’s text to "Key Pressed!".
* Use the `.bind()` method for key presses and mouse clicks.

##### **Sample Code**:

```python
import tkinter as tk

def on_button_click(event):
    label.config(text="Button Clicked!")

def on_key_press(event):
    label.config(text="Key Pressed!")

# Create main window
window = tk.Tk()
window.title("Event Handling Example")

# Create a label
label = tk.Label(window, text="Hello, Tkinter!")
label.pack()

# Create a button
button = tk.Button(window, text="Click Me")
button.pack()

# Bind events
button.bind("<Button-1>", on_button_click)
window.bind("<Return>", on_key_press)

window.mainloop()
```

---

#### **1:40 PM - 2:10 PM: Exercise 2 - Working with Frames and Containers**

* **Objective**: Organize widgets using frames and layout management.

##### **Instructions**:

1. **Create a window** with two frames:

   * **Frame 1**: Contains a `Label` and an `Entry` widget.
   * **Frame 2**: Contains two buttons: one to change the label text and one to clear the entry field.
2. **Use `.pack()` or `.grid()`** to arrange widgets inside the frames.

##### **Exercise Tasks**:

* Create two frames (`frame1` and `frame2`).
* Inside `frame1`, place a `Label` and an `Entry`.
* Inside `frame2`, place two buttons:

  * One button changes the label text based on the entry field input.
  * One button clears the entry field.

##### **Sample Code**:

```python
import tkinter as tk

def change_label():
    label.config(text=entry.get())

def clear_entry():
    entry.delete(0, tk.END)

# Create main window
window = tk.Tk()

# Frame 1
frame1 = tk.Frame(window)
frame1.pack(padx=10, pady=10)

label = tk.Label(frame1, text="Enter Text:")
label.pack(side=tk.LEFT)

entry = tk.Entry(frame1)
entry.pack(side=tk.LEFT)

# Frame 2
frame2 = tk.Frame(window)
frame2.pack(padx=10, pady=10)

change_button = tk.Button(frame2, text="Change Label", command=change_label)
change_button.pack(side=tk.LEFT)

clear_button = tk.Button(frame2, text="Clear", command=clear_entry)
clear_button.pack(side=tk.LEFT)

window.mainloop()
```

---

#### **2:10 PM - 2:40 PM: Exercise 3 - Dialog Boxes and Message Boxes**

* **Objective**: Work with message boxes and file dialogs for user interaction.

##### **Instructions**:

1. **Create a button** that opens a message box when clicked.

   * Show an information message when the button is clicked (using `tkinter.messagebox.showinfo()`).
2. **Create another button** that opens a file dialog to let the user select a file (using `tkinter.filedialog.askopenfilename()`).

   * Print the file path to the console.

##### **Exercise Tasks**:

* Add a button that, when clicked, shows a message box with a custom message.
* Add another button that opens a file dialog and prints the selected file path.

##### **Sample Code**:

```python
import tkinter as tk
from tkinter import messagebox
from tkinter import filedialog

def show_message():
    messagebox.showinfo("Information", "This is an info message!")

def open_file_dialog():
    file_path = filedialog.askopenfilename()
    print(f"Selected file: {file_path}")

# Create main window
window = tk.Tk()

# Button for message box
message_button = tk.Button(window, text="Show Info", command=show_message)
message_button.pack(pady=10)

# Button for file dialog
file_button = tk.Button(window, text="Open File", command=open_file_dialog)
file_button.pack(pady=10)

window.mainloop()
```

---

#### **2:40 PM - 3:30 PM: Exercise 4 - Final Project Development**

* **Objective**: Integrate everything learned so far to build a complete Tkinter application.

##### **Instructions**:

1. **Choose one of the following final projects**:

   * **To-Do List App**: Create a simple app to add, remove, and view tasks.
   * **Simple Calculator**: Create a basic calculator with buttons for digits and operations.
   * **Currency Converter**: Create a currency converter that takes an amount and converts it to another currency (you can hardcode conversion rates).

2. **Develop the Application**:

   * **Project Requirements**:

     * Use frames to organize widgets.
     * Add buttons, labels, and entry widgets.
     * Implement event handling (e.g., button clicks to perform actions).
     * Optionally, use file dialogs to load/save data (for the To-Do list app).

##### **Support**:

* Provide guidance as learners work through their projects. Encourage them to break the project into smaller tasks and build it step by step.
* **Checkpoints**: Ask learners to show you their progress periodically to ensure they are on track.

---

#### **3:30 PM - 4:00 PM: Lab Wrap-Up and Project Showcases**

* **Objective**: Wrap up the lab and give learners a chance to showcase their work.

##### **Instructions**:

1. **Lab Wrap-Up**:

   * Ask learners to finish their final project and clean up their code.
   * Review key concepts learned today (event handling, frames, dialogs).
2. **Showcase**:

   * Allow a few learners to showcase their final project (optional).
   * Provide constructive feedback and suggestions for further improvement.

---

### **Materials Needed for the Lab**:

* **Python 3.x** with Tkinter installed.
* **Sample code snippets** (provided in exercises).
* **Computers** with access to a Python environment or cloud-based IDE.

---

This **Day 2 Lab** allows learners to apply the concepts from Day 2 and build practical applications. It provides a structured, step-by-step approach to help them practice and refine their Tkinter skills while creating functional apps.
