# Ex.06 Design of a Standard Calculator
## Date: 10/12/2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Modern Calculator</title>
  <style>
    :root {
      --bg-gradient-start: #0f172a;
      --bg-gradient-end: #1e293b;
      --calc-bg: #111827;
      --display-bg: #0b0f19;
      --btn-bg: #1f2937;
      --btn-hover: #374151;
      --btn-active: #4b5563;
      --operator-bg: #2563eb;
      --operator-hover: #1d4ed8;
      --clear-bg: #dc2626;
      --clear-hover: #b91c1c;
      --delete-bg: #d97706;
      --delete-hover: #b45309;
      --equals-bg: #059669;
      --equals-hover: #047857;
      --text-primary: #f8fafc;
      --text-secondary: #94a3b8;
      --border-color: rgba(255, 255, 255, 0.08);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
    }

    body {
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: linear-gradient(135deg, var(--bg-gradient-start), var(--bg-gradient-end));
      padding: 1rem;
    }

    .calculator-container {
      width: 100%;
      max-width: 360px;
    }

    .calculator {
      background-color: var(--calc-bg);
      border-radius: 20px;
      padding: 1.5rem;
      box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.6);
      border: 1px solid var(--border-color);
    }

    .display {
      background-color: var(--display-bg);
      border-radius: 12px;
      padding: 1.25rem 1rem;
      margin-bottom: 1.25rem;
      text-align: right;
      word-wrap: break-word;
      word-break: break-all;
      min-height: 96px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      border: 1px solid var(--border-color);
    }

    .previous-operand {
      color: var(--text-secondary);
      font-size: 0.95rem;
      min-height: 1.25rem;
    }

    .current-operand {
      color: var(--text-primary);
      font-size: 2.1rem;
      font-weight: 600;
      letter-spacing: 0.5px;
    }

    .buttons-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 0.75rem;
    }

    .btn {
      background-color: var(--btn-bg);
      color: var(--text-primary);
      border: none;
      border-radius: 12px;
      padding: 1.1rem 0;
      font-size: 1.25rem;
      font-weight: 500;
      cursor: pointer;
      transition: transform 0.08s ease, background-color 0.15s ease;
      user-select: none;
    }

    .btn:hover {
      background-color: var(--btn-hover);
    }

    .btn:active {
      transform: scale(0.96);
      background-color: var(--btn-active);
    }

    .span-two {
      grid-column: span 2;
    }

    .btn-operator {
      background-color: var(--operator-bg);
      font-weight: 600;
    }

    .btn-operator:hover {
      background-color: var(--operator-hover);
    }

    .btn-clear {
      background-color: var(--clear-bg);
      font-weight: 600;
    }

    .btn-clear:hover {
      background-color: var(--clear-hover);
    }

    .btn-delete {
      background-color: var(--delete-bg);
      font-size: 1.05rem;
      font-weight: 600;
    }

    .btn-delete:hover {
      background-color: var(--delete-hover);
    }

    .btn-equals {
      background-color: var(--equals-bg);
      font-weight: 600;
    }

    .btn-equals:hover {
      background-color: var(--equals-hover);
    }
  </style>
</head>
<body>
  <main class="calculator-container">
    <div class="calculator" role="region" aria-label="Calculator">
      <div class="display">
        <div id="previous-operand" class="previous-operand" aria-live="polite"></div>
        <div id="current-operand" class="current-operand" aria-live="polite">0</div>
      </div>

      <div class="buttons-grid">
        <button type="button" class="btn btn-clear span-two" data-action="clear">C</button>
        <button type="button" class="btn btn-delete" data-action="delete">DEL</button>
        <button type="button" class="btn btn-operator" data-operator="÷">÷</button>

        <button type="button" class="btn" data-number="7">7</button>
        <button type="button" class="btn" data-number="8">8</button>
        <button type="button" class="btn" data-number="9">9</button>
        <button type="button" class="btn btn-operator" data-operator="×">×</button>

        <button type="button" class="btn" data-number="4">4</button>
        <button type="button" class="btn" data-number="5">5</button>
        <button type="button" class="btn" data-number="6">6</button>
        <button type="button" class="btn btn-operator" data-operator="−">−</button>

        <button type="button" class="btn" data-number="1">1</button>
        <button type="button" class="btn" data-number="2">2</button>
        <button type="button" class="btn" data-number="3">3</button>
        <button type="button" class="btn btn-operator" data-operator="+">+</button>

        <button type="button" class="btn" data-number="0">0</button>
        <button type="button" class="btn" data-number=".">.</button>
        <button type="button" class="btn btn-equals span-two" data-action="equals">=</button>
      </div>
    </div>
  </main>

  <script>
    class Calculator {
      constructor(previousOperandElement, currentOperandElement) {
        this.previousOperandElement = previousOperandElement;
        this.currentOperandElement = currentOperandElement;
        this.clear();
      }

      clear() {
        this.currentOperand = '0';
        this.previousOperand = '';
        this.operation = undefined;
        this.isError = false;
        this.shouldResetScreen = false;
      }

      delete() {
        if (this.isError) {
          this.clear();
          return;
        }
        if (this.shouldResetScreen) return;

        if (this.currentOperand.length === 1 || (this.currentOperand.length === 2 && this.currentOperand.startsWith('-'))) {
          this.currentOperand = '0';
        } else {
          this.currentOperand = this.currentOperand.slice(0, -1);
        }
      }

      appendNumber(number) {
        if (this.isError) {
          this.clear();
        }

        if (this.shouldResetScreen) {
          this.currentOperand = number === '.' ? '0.' : number;
          this.shouldResetScreen = false;
          return;
        }

        if (number === '.' && this.currentOperand.includes('.')) return;

        if (this.currentOperand === '0' && number !== '.') {
          this.currentOperand = number;
        } else {
          this.currentOperand += number;
        }
      }

      chooseOperation(operation) {
        if (this.isError) {
          this.clear();
        }

        if (this.currentOperand === '' && this.previousOperand !== '') {
          this.operation = operation;
          return;
        }

        if (this.previousOperand !== '' && !this.shouldResetScreen) {
          this.compute();
          if (this.isError) return;
        }

        this.operation = operation;
        this.previousOperand = this.currentOperand;
        this.shouldResetScreen = true;
      }

      compute() {
        if (this.isError || this.operation == null || this.shouldResetScreen) return;

        const prev = parseFloat(this.previousOperand);
        const current = parseFloat(this.currentOperand);

        if (isNaN(prev) || isNaN(current)) return;

        let computation;
        switch (this.operation) {
          case '+':
            computation = prev + current;
            break;
          case '−':
            computation = prev - current;
            break;
          case '×':
            computation = prev * current;
            break;
          case '÷':
            if (current === 0) {
              this.currentOperand = 'Cannot divide by 0';
              this.previousOperand = '';
              this.operation = undefined;
              this.isError = true;
              return;
            }
            computation = prev / current;
            break;
          default:
            return;
        }

        // Prevent floating-point precision issues (e.g., 0.1 + 0.2)
        computation = Math.round(computation * 1e10) / 1e10;

        this.currentOperand = computation.toString();
        this.operation = undefined;
        this.previousOperand = '';
        this.shouldResetScreen = true;
      }

      formatDisplayNumber(number) {
        if (this.isError) return number;
        const stringNumber = number.toString();
        const integerDigits = parseFloat(stringNumber.split('.')[0]);
        const decimalDigits = stringNumber.split('.')[1];
        let integerDisplay;

        if (isNaN(integerDigits)) {
          integerDisplay = '';
        } else {
          integerDisplay = integerDigits.toLocaleString('en', { maximumFractionDigits: 0 });
        }

        if (decimalDigits != null) {
          return `${integerDisplay}.${decimalDigits}`;
        }
        return integerDisplay;
      }

      updateDisplay() {
        this.currentOperandElement.textContent = this.formatDisplayNumber(this.currentOperand);
        if (this.operation != null) {
          this.previousOperandElement.textContent = `${this.formatDisplayNumber(this.previousOperand)} ${this.operation}`;
        } else {
          this.previousOperandElement.textContent = '';
        }
      }
    }

    const numberButtons = document.querySelectorAll('[data-number]');
    const operatorButtons = document.querySelectorAll('[data-operator]');
    const equalsButton = document.querySelector('[data-action="equals"]');
    const deleteButton = document.querySelector('[data-action="delete"]');
    const clearButton = document.querySelector('[data-action="clear"]');
    const previousOperandElement = document.getElementById('previous-operand');
    const currentOperandElement = document.getElementById('current-operand');

    const calculator = new Calculator(previousOperandElement, currentOperandElement);

    numberButtons.forEach((button) => {
      button.addEventListener('click', () => {
        calculator.appendNumber(button.dataset.number);
        calculator.updateDisplay();
      });
    });

    operatorButtons.forEach((button) => {
      button.addEventListener('click', () => {
        calculator.chooseOperation(button.dataset.operator);
        calculator.updateDisplay();
      });
    });

    equalsButton.addEventListener('click', () => {
      calculator.compute();
      calculator.updateDisplay();
    });

    clearButton.addEventListener('click', () => {
      calculator.clear();
      calculator.updateDisplay();
    });

    deleteButton.addEventListener('click', () => {
      calculator.delete();
      calculator.updateDisplay();
    });

    // Keyboard support
    document.addEventListener('keydown', (e) => {
      if ((e.key >= '0' && e.key <= '9') || e.key === '.') {
        calculator.appendNumber(e.key);
        calculator.updateDisplay();
      } else if (e.key === '+' || e.key === '-') {
        calculator.chooseOperation(e.key === '-' ? '−' : '+');
        calculator.updateDisplay();
      } else if (e.key === '*') {
        calculator.chooseOperation('×');
        calculator.updateDisplay();
      } else if (e.key === '/') {
        e.preventDefault();
        calculator.chooseOperation('÷');
        calculator.updateDisplay();
      } else if (e.key === 'Enter' || e.key === '=') {
        e.preventDefault();
        calculator.compute();
        calculator.updateDisplay();
      } else if (e.key === 'Backspace') {
        calculator.delete();
        calculator.updateDisplay();
      } else if (e.key === 'Escape') {
        calculator.clear();
        calculator.updateDisplay();
      }
    });
  </script>
</body>
</html>
```

## OUTPUT:
<img width="1917" height="1012" alt="image" src="https://github.com/user-attachments/assets/f8968684-532e-453f-ac3a-8130eb88fd50" />



## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
