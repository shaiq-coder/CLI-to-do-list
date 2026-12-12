# 💻 Python CLI To-Do App

**BLUF:** A lightweight, persistent command-line interface (CLI) To-Do List application built in Python. 

This project demonstrates practical data persistence using File I/O operations without relying on external databases. It was built to solidify foundational programming concepts including control flow, exception handling, and context managers.

## 🚀 Features
* **Persistent Storage:** Tasks are saved to a local `tasks.txt` file, meaning your data survives after closing the program.
* **Input Validation:** Prevents crashes using `try-except` blocks if non-numeric data is entered during deletion.
* **Dynamic Indexing:** Automatically numbers tasks sequentially using Python's `enumerate()` function.
* **Clean UI:** Minimalist terminal-based menu for rapid task management.

## 🛠️ Tech Stack & Concepts
* **Language:** Python 3
* **Core Concepts:** 
  * File I/O (`read`, `write`, `append`)
  * Context Managers (`with open`)
  * Error Handling (`ValueError` exceptions)
  * Module imports (`os` for file path verification)

## ⚙️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/shaiq-coder/CLI-to-do-list.git
   ```
2. Navigate to the project directory:
   ```bash
   cd CLI-to-do-list
   ```
3. Run the application:
   ```bash
   python main.py
   ``
**Requirements:** Python 3 installed on your system. No external libraries are required.

## 📸 Screenshots

### 1. Viewing Tasks
![Application Menu](3.%20screenshots/Screenshot%202026-12-12%20180433.png)

### 2. Adding Tasks
![Adding Tasks](https://github.com/shaiq-coder/CLI-to-do-list/blob/cfbc9dbaf15f27d0b87e446ee815710cea77fc4f/3.%20screenshots/Screenshot%202026-12-12%20182850.png?raw=true)

### 3. Deleting Tasks
![Viewing Tasks](3.%20screenshots/Screenshot%202026-12-12%20180619.png)

### 4. Exiting
![Managing Tasks](3.%20screenshots/Screenshot%202026-12-12%20180638.png)
