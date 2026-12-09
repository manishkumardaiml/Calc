# Ex.06 Design of a Standard Calculator
## Date:09-12-2026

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

~~~
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Standard Calculator</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    min-height: 100vh; display: flex; align-items: center; justify-content: center;
    background: linear-gradient(135deg, #1e293b, #0f172a);
    font-family: "Segoe UI", Roboto, Arial, sans-serif;
  }
  .calculator {
    width: 340px; max-width: 94vw; padding: 18px;
    background: #111827; border-radius: 20px;
    box-shadow: 0 20px 50px rgba(0,0,0,.5);
  }
  .screen {
    background: #0b1220; border-radius: 12px; padding: 14px 16px;
    margin-bottom: 16px; text-align: right; min-height: 92px; overflow: hidden;
  }
  .history { color: #64748b; font-size: .95rem; min-height: 1.3em; word-break: break-all; }
  .display { color: #f8fafc; font-size: 2.4rem; font-weight: 600; margin-top: 6px; white-space: nowrap; overflow-x: auto; }
  .keys { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; }
  .key {
    padding: 16px 0; font-size: 1.15rem; border: none; border-radius: 12px;
    background: #1f2937; color: #e5e7eb; cursor: pointer;
    transition: transform .08s, filter .15s;
  }
  .key:hover { filter: brightness(1.25); }
  .key:active { transform: scale(.94); }
  .key.fn { background: #374151; color: #fbbf24; }
  .key.op { background: #1d4ed8; color: #fff; }
  .key.op.active { background: #f8fafc; color: #1d4ed8; }
  .key.equals { background: #16a34a; color: #fff; }
</style>
</head>
<body>
  <main class="calculator" aria-label="Calculator">
    <div class="screen">
      <div id="history" class="history"></div>
      <div id="display" class="display">0</div>
    </div>

    <div class="keys">
      <button class="key fn" data-action="clear">AC</button>
      <button class="key fn" data-action="backspace">&#9003;</button>
      <button class="key fn" data-action="percent">%</button>
      <button class="key op" data-operator="/">&divide;</button>

      <button class="key fn" data-action="sqrt">&radic;x</button>
      <button class="key fn" data-action="square">x&sup2;</button>
      <button class="key op" data-operator="^">x<sup>y</sup></button>
      <button class="key op" data-operator="*">&times;</button>

      <button class="key" data-digit="7">7</button>
      <button class="key" data-digit="8">8</button>
      <button class="key" data-digit="9">9</button>
      <button class="key op" data-operator="-">&minus;</button>

      <button class="key" data-digit="4">4</button>
      <button class="key" data-digit="5">5</button>
      <button class="key" data-digit="6">6</button>
      <button class="key op" data-operator="+">+</button>

      <button class="key" data-digit="1">1</button>
      <button class="key" data-digit="2">2</button>
      <button class="key" data-digit="3">3</button>
      <button class="key op" data-operator="mod">mod</button>

      <button class="key" data-action="negate">&plusmn;</button>
      <button class="key" data-digit="0">0</button>
      <button class="key" data-action="decimal">.</button>
      <button class="key equals" data-action="equals">=</button>
    </div>
  </main>

<script>
// Standard Calculator
// Operations: Addition, Subtraction, Multiplication, Division, Modulus, Power
// Extras: Square root, Square, Percentage, Negate, Backspace, Clear

const displayEl = document.getElementById("display");
const historyEl = document.getElementById("history");
const SYMBOLS = { "+": "+", "-": "−", "*": "×", "/": "÷", "mod": "mod", "^": "^" };

let current = "0";      // number being typed / shown
let previous = null;    // first operand
let operator = null;    // pending operator
let overwrite = false;  // next digit replaces the display
let hasError = false;

function calculate(a, b, op) {
  switch (op) {
    case "+": return a + b;
    case "-": return a - b;
    case "*": return a * b;
    case "/":
      if (b === 0) throw new Error("Cannot divide by 0");
      return a / b;
    case "mod":
      if (b === 0) throw new Error("Cannot divide by 0");
      return a % b;
    case "^": return Math.pow(a, b);
  }
}

function clean(n) {
  // removes floating point noise (0.1 + 0.2 -> 0.3)
  return String(parseFloat(n.toPrecision(12)));
}

function updateDisplay() {
  displayEl.textContent = current;
  historyEl.textContent = previous !== null && operator ? previous + " " + SYMBOLS[operator] : "";
  document.querySelectorAll(".key.op").forEach(function (btn) {
    btn.classList.toggle("active", operator === btn.dataset.operator && overwrite);
  });
}

function showError(message) {
  current = message; previous = null; operator = null;
  overwrite = true; hasError = true;
  updateDisplay();
}

function clearAll() {
  current = "0"; previous = null; operator = null;
  overwrite = false; hasError = false;
  updateDisplay();
}

function resetIfError() { if (hasError) clearAll(); }

function inputDigit(d) {
  resetIfError();
  if (overwrite || current === "0") { current = d; overwrite = false; }
  else if (current.replace(/[-.]/g, "").length < 15) { current += d; }
  updateDisplay();
}

function inputDecimal() {
  resetIfError();
  if (overwrite) { current = "0."; overwrite = false; }
  else if (!current.includes(".")) { current += "."; }
  updateDisplay();
}

function backspace() {
  if (hasError || overwrite) return;
  current = current.length > 1 ? current.slice(0, -1) : "0";
  if (current === "-") current = "0";
  updateDisplay();
}

function chooseOperator(op) {
  resetIfError();
  if (operator && !overwrite) {   // chained: 2 + 3 + 4
    evaluate(true);
    if (hasError) return;
  }
  previous = current;
  operator = op;
  overwrite = true;
  updateDisplay();
}

function evaluate(chain) {
  if (hasError || operator === null || previous === null) return;
  try {
    const result = clean(calculate(parseFloat(previous), parseFloat(current), operator));
    const expression = previous + " " + SYMBOLS[operator] + " " + current + " =";
    current = result;
    previous = null;
    operator = null;
    overwrite = true;
    updateDisplay();
    if (!chain) historyEl.textContent = expression;
  } catch (err) {
    showError(err.message);
  }
}

function unary(fn) {
  resetIfError();
  try {
    const result = fn(parseFloat(current));
    if (!isFinite(result)) throw new Error("Invalid input");
    current = clean(result);
    overwrite = true;
    updateDisplay();
  } catch (err) {
    showError(err.message);
  }
}

function sqrt() {
  unary(function (x) {
    if (x < 0) throw new Error("Invalid input");
    return Math.sqrt(x);
  });
}
function square()  { unary(function (x) { return x * x; }); }
function percent() { unary(function (x) { return x / 100; }); }
function negate() {
  resetIfError();
  if (current === "0") return;
  current = current.startsWith("-") ? current.slice(1) : "-" + current;
  updateDisplay();
}

// Mouse / touch
document.querySelector(".keys").addEventListener("click", function (e) {
  const btn = e.target.closest("button");
  if (!btn) return;
  if (btn.dataset.digit !== undefined) return inputDigit(btn.dataset.digit);
  if (btn.dataset.operator) return chooseOperator(btn.dataset.operator);
  switch (btn.dataset.action) {
    case "decimal":   return inputDecimal();
    case "equals":    return evaluate(false);
    case "clear":     return clearAll();
    case "backspace": return backspace();
    case "percent":   return percent();
    case "sqrt":      return sqrt();
    case "square":    return square();
    case "negate":    return negate();
  }
});

// Keyboard
document.addEventListener("keydown", function (e) {
  if (/^[0-9]$/.test(e.key)) inputDigit(e.key);
  else if (e.key === ".") inputDecimal();
  else if (["+", "-", "*", "/"].includes(e.key)) { e.preventDefault(); chooseOperator(e.key); }
  else if (e.key === "^") chooseOperator("^");
  else if (e.key === "m") chooseOperator("mod");
  else if (e.key === "%") percent();
  else if (e.key === "Enter" || e.key === "=") { e.preventDefault(); evaluate(false); }
  else if (e.key === "Backspace") backspace();
  else if (e.key === "Escape" || e.key.toLowerCase() === "c") clearAll();
});

updateDisplay();
</script>
</body>
</html>

~~~

## OUTPUT:
<img width="1917" height="1021" alt="image" src="https://github.com/user-attachments/assets/a9aa7bf8-ccb1-4a71-b040-8f1677885459" />

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
