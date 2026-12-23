# Employee Management System

### A Python Object-Oriented Programming (OOP) Console Application for Managing Persons, Employees, and Managers

## Project Structure

## Features

* **Create Records:** Easily add new entries for `Person`, `Employee`, and `Manager` via an interactive command-line menu.
* **OOP Principles Demonstrated:**
  * **Encapsulation:** Private attributes (`__employee_id`, `__salary`) in the `Employee` class with dedicated getter and setter methods.
  * **Inheritance:** Multi-level and hierarchical inheritance (`Person` $\rightarrow$ `Employee` $\rightarrow$ `Manager` / `Developer`).
  * **Polymorphism:** Method overriding with the `display()` method tailored to each specific class.
* **Dynamic Filtering:** View records categorized specifically by Person, Employee, or Manager.
* **Interactive CLI:** Clean, loop-based menu system with clear prompts and status messages.
* **Extensible Structure:** Includes a `Developer` class ready to be integrated into the main menu.

## Technologies Used

* **Language:** Python 3.x
* **Concepts:** Object-Oriented Programming (Classes, Inheritance, Encapsulation, Polymorphism), Lists, Loops, and Conditional Statements.
* **Environment:** Command Line Interface (CLI) / Terminal

## How to Run the Project

1. **Prerequisites:** Ensure you have Python 3 installed on your system. You can check by running:
   ```bash
   python --version
   ```
2. **Save the Code:** Save your Python script as `employee_management.py`.
3. **Execute the Script:** Open your terminal or command prompt, navigate to the directory containing the file, and run:
   ```bash
   python employee_management.py
   ```
4. **Interact with the Menu:** Follow the on-screen prompts (choices `1` to `5`) to create and display records.

```text
employee-management-system/
│
├── employee_management.py    # Main Python script containing OOP classes & CLI menu
├── output.png                # Screenshot of the program output (placeholder)
└── README.md                 # Project documentation
```

## Output Image

*(Replace the placeholder path below with the actual path or URL to your terminal screenshot)*

![Program Output](output.png)

## Conclusion

This project successfully demonstrates the core principles of Object-Oriented Programming in Python. By structuring real-world entities (`Person`, `Employee`, `Manager`, `Developer`) into a clean class hierarchy, the application provides a solid, maintainable foundation that can easily be expanded with features like file storage, database integration, or menu support for the `Developer` class.

## Author

* **Name:** [Your Name Here]
