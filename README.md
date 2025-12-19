# Python GUI Calculator (Event-Driven)

A functional, desktop-based calculator application implemented in **Python** using the **Tkinter** library. This project demonstrates a clean implementation of **event-driven programming** and **GUI layout management**.

## Features
- **Standard Arithmetic:** Supports addition, subtraction, multiplication, and modulus operations.
- **Event-Driven Architecture:** Uses `.bind()` for handling button clicks, demonstrating a professional approach to capturing widget events.
- **Robust Error Handling:** Specifically engineered to handle `ZeroDivisionError` and prevent application crashes during invalid operations.
- **Responsive Interface:** Features a "raised" relief button design with a dark-themed aesthetic for a modern tactile feel.
- **Dynamic Display:** Utilizes `StringVar` and real-time buffer updating for seamless user interaction.

## How it Works
The application logic is centered around a centralized **Event Dispatcher** pattern:

1. **Event Capture:** When a user clicks a button, a `<Button-1>` event is triggered and sent to the `click` function.
2. **Context Extraction:** The function uses `.widget.cget("text")` to determine which specific button was pressed.
3. **Logic Routing:**
   - **`=`**: Triggers the expression evaluator, converting string-based input into mathematical results.
   - **`C`**: Resets the internal buffer and clears the display.
   - **Default**: Appends the button's character to the existing input string.
4. **Validation:** Before evaluating, the logic checks for specific data types and error states to maintain application stability.



## Usage
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/MokshJn/python-gui-calculator.git](https://github.com/MokshJn/python-gui-calculator.git)
