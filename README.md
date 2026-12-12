# Ex.06 Design of a Standard Calculator
## Date: 12/12/2026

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
<html>
<head>
    <title>My Calculator</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: #f5f3ef;
            font-family: Arial, sans-serif;
        }

        .calculator {
            width: 350px;
            padding: 35px;
            border: 5px solid black;
            border-radius: 25px;
            background: #f8f7f4;
        }

        .display {
            width: 100%;
            height: 90px;
            border: 5px solid black;
            border-radius: 8px;
            margin-bottom: 35px;
            display: flex;
            justify-content: flex-end;
            align-items: center;
            padding: 10px;
            font-size: 32px;
            overflow: hidden;
            background: white;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 12px;
        }

        button {
            height: 65px;
            border: 4px solid black;
            border-radius: 9px;
            background: transparent;
            font-size: 25px;
            font-weight: bold;
            color: #58cbd9;
            cursor: pointer;
        }

        button:hover {
            background: #dff7f8;
        }

        .operator {
            color: black;
        }

        .clear {
            color: #e05b5b;
        }

        .equal {
            background: #58cbd9;
            color: white;
        }

        .equal:hover {
            background: #35b5c5;
        }

    </style>
</head>

<body>

    <div class="calculator">

        <div class="display" id="display">0</div>

        <div class="buttons">

            <button onclick="press('7')">7</button>
            <button onclick="press('8')">8</button>
            <button onclick="press('9')">9</button>
            <button class="operator" onclick="press('/')">÷</button>

            <button onclick="press('4')">4</button>
            <button onclick="press('5')">5</button>
            <button onclick="press('6')">6</button>
            <button class="operator" onclick="press('*')">×</button>

            <button onclick="press('1')">1</button>
            <button onclick="press('2')">2</button>
            <button onclick="press('3')">3</button>
            <button class="operator" onclick="press('-')">−</button>

            <button onclick="press('0')">0</button>
            <button onclick="press('.')">.</button>
            <button class="clear" onclick="clearDisplay()">C</button>
            <button class="operator" onclick="press('+')">+</button>
            <button onclick="backspace()">⌫</button>

        </div>

        <button class="equal"
            style="width:100%; margin-top:12px;"
            onclick="calculate()">=</button>

    </div>

    <script>

        let display = document.getElementById("display");

        let firstNumber = "";
        let secondNumber = "";
        let operator = "";
        let newNumber = false;

        function press(value) {

            if (value >= "0" && value <= "9" || value === ".") {

                if (newNumber) {
                    display.innerText = "0";
                    newNumber = false;
                }

                if (value === "." && display.innerText.includes(".")) {
                    return;
                }

                if (display.innerText === "0" && value !== ".") {
                    display.innerText = value;
                } else {
                    display.innerText += value;
                }

            } else {

                firstNumber = display.innerText;
                operator = value;
                newNumber = true;

            }
        }

        function calculate() {

            if (operator === "") return;

            secondNumber = display.innerText;

            let a = parseFloat(firstNumber);
            let b = parseFloat(secondNumber);
            let result;

            if (operator === "+") {
                result = a + b;
            }
            else if (operator === "-") {
                result = a - b;
            }
            else if (operator === "*") {
                result = a * b;
            }
            else if (operator === "/") {

                if (b === 0) {
                    display.innerText = "Error";
                    operator = "";
                    newNumber = true;
                    return;
                }

                result = a / b;
            }

            display.innerText = String(Number(result.toPrecision(10)));

            operator = "";
            newNumber = true;
        }

        function clearDisplay() {

            display.innerText = "0";
            firstNumber = "";
            secondNumber = "";
            operator = "";
            newNumber = false;

        }
        function backspace() {
            if (newNumber) 
            {
                return;
            }

            if (display.innerText.length > 1) {
                display.innerText = display.innerText.slice(0, -1);
            } else {
                display.innerText = "0";
            }
        }

    </script>

</body>
</html>
```

## OUTPUT:
![alt text](<Screenshot (26).png>)

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
