## **Quiz - Day 1: Tkinter Crash Course**

### **Quiz Overview**

* **Duration**: 15-20 minutes
* **Format**: Multiple Choice and Short Answer
* **Objective**: Assess learners' understanding of Tkinter basics, widget usage, and layout management.

---

### **Section 1: Multiple Choice Questions**

1. **What is the purpose of the `mainloop()` function in Tkinter?**

   * A) To create widgets
   * B) To display the window
   * C) To keep the window open and responsive
   * D) To close the window

   **Answer**: C) To keep the window open and responsive

---

2. **Which of the following is the correct syntax to create a Tkinter window?**

   * A) `window = Tk()`
   * B) `window = tkinter.Window()`
   * C) `window = tk.create()`
   * D) `window = window.create()`

   **Answer**: A) `window = Tk()`

---

3. **Which widget would you use to display text in Tkinter?**

   * A) `Button`
   * B) `Label`
   * C) `Entry`
   * D) `Canvas`

   **Answer**: B) `Label`

---

4. **Which of the following geometry managers is used for precise placement of widgets in Tkinter?**

   * A) `pack()`
   * B) `place()`
   * C) `grid()`
   * D) `layout()`

   **Answer**: B) `place()`

---

5. **In Tkinter, how can you retrieve the text input from an `Entry` widget?**

   * A) `entry.get()`
   * B) `entry.input()`
   * C) `entry.text()`
   * D) `entry.value()`

   **Answer**: A) `entry.get()`

---

### **Section 2: Short Answer Questions**

1. **What does the `pack()` geometry manager do in Tkinter?**

   **Answer**: `pack()` is a simple geometry manager that automatically arranges widgets within a window in a top-to-bottom or left-to-right order, depending on the parameters passed to it.

---

2. **Explain the difference between `pack()` and `grid()` in Tkinter.**

   **Answer**: `pack()` places widgets in a simple sequential order, either top-to-bottom or left-to-right, while `grid()` arranges widgets in a table-like structure, allowing you to control their placement in rows and columns. `grid()` is more flexible than `pack()` for creating complex layouts.

---

3. **How would you change the size of a Tkinter window?**

   **Answer**: The size of a Tkinter window can be set using the `geometry()` method, with the syntax:
   `window.geometry("widthxheight")`, where `width` and `height` are the desired dimensions in pixels.

---

4. **What is the purpose of the `Button` widget in Tkinter, and how can it be used in an application?**

   **Answer**: The `Button` widget in Tkinter is used to create clickable buttons. When a button is clicked, it can trigger an event or action, such as updating a label or calling a function. It is often used with a callback function linked to the `command` attribute.

---

5. **Write a simple function in Python that changes the text of a label when a button is clicked.**

   **Answer**:

   ```python
   def change_label_text():
       label.config(text="Button Clicked!")
   ```

   In this example, when the button is clicked, the `change_label_text()` function updates the `label` widget’s text to "Button Clicked!".

---

### **Bonus Question**

1. **If you want to place multiple widgets side-by-side (horizontally) in Tkinter, which geometry manager would you typically use?**

   **Answer**: `pack(side="left")` — This would pack the widgets from left to right horizontally. Alternatively, `grid()` can also be used, but `pack()` is more straightforward for simple horizontal arrangements.

---

### **Quiz Instructions for Learners**

1. **Multiple Choice Questions**: Choose the correct answer for each question.
2. **Short Answer Questions**: Provide brief explanations for each question. If necessary, write code to illustrate your answer.
3. After completing the quiz, review your answers to ensure accuracy.
4. Once you’re done, submit the quiz to your instructor for feedback.

---

### **Quiz Grading Rubric**

* **Multiple Choice**: 1 point per correct answer.
* **Short Answer**: 2 points per correct and well-explained answer.

  * 1 point for a partial but relevant answer.
  * 0 points for incorrect or incomplete answers.

---

### **Next Steps after Quiz**

Once the quiz is completed and graded, the instructor should:

* Provide feedback on any commonly misunderstood concepts.
* Offer additional examples or exercises to reinforce difficult topics.
* Briefly review any key points from Day 1 before moving on to the more advanced topics on **Day 2**.

---

This quiz will help solidify learners' understanding of Tkinter’s core concepts, and it will also identify any areas where they may need further clarification or practice. It’s a great checkpoint before moving on to more complex GUI concepts in Day 2!
