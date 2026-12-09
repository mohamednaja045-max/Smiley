# Ex07 Smiley Drawing using HTML5 Canvas
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
~~~

<!DOCTYPE html>
<html>
<head>
    <title>Simple Calculator</title>
    <style>
        body {
            font-family: Arial;
            background: #dfe6e9;
            display: flex;
            justify-content: center;
            margin-top: 80px;
        }

        .calculator {
            background: #222;
            padding: 20px;
            border-radius: 15px;
            width: 280px;
        }

        input {
            width: 95%;
            height: 50px;
            font-size: 25px;
            text-align: right;
            margin-bottom: 15px;
        }

        button {
            width: 60px;
            height: 50px;
            margin: 2px;
            font-size: 20px;
            cursor: pointer;
            border: none;
            border-radius: 8px;
        }

        button:hover {
            background: orange;
        }
    </style>
</head>
<body>

<div class="calculator">
    <input type="text" id="display" value="0" readonly>

    <br>
    <button onclick="clearDisplay()">C</button>
    <button onclick="del()">DEL</button>
    <button onclick="add('/')">÷</button>
    <button onclick="add('*')">×</button>

    <br>
    <button onclick="add('7')">7</button>
    <button onclick="add('8')">8</button>
    <button onclick="add('9')">9</button>
    <button onclick="add('-')">-</button>

    <br>
    <button onclick="add('4')">4</button>
    <button onclick="add('5')">5</button>
    <button onclick="add('6')">6</button>
    <button onclick="add('+')">+</button>

    <br>
    <button onclick="add('1')">1</button>
    <button onclick="add('2')">2</button>
    <button onclick="add('3')">3</button>
    <button onclick="calculate()">=</button>

    <br>
    <button onclick="add('0')">0</button>
    <button onclick="add('.')">.</button>
</div>

<script>
    let display = document.getElementById("display");

    function add(value) {
        if (display.value === "0" ||
            display.value === "Error" ||
            display.value === "Cannot divide by 0") {
            display.value = "";
        }
        display.value += value;
    }

    function clearDisplay() {
        display.value = "0";
    }

    function del() {
        display.value = display.value.slice(0, -1) || "0";
    }

    function calculate() {
        try {
            let result = Function(
                "return " + display.value
            )();

            if (!Number.isFinite(result)) {
                display.value = "Cannot divide by 0";
            } else {
                display.value = result;
            }
        } catch {
            display.value = "Error";
        }
    }
</script>

</body>
</html>

~~~


## OUTPUT
<img width="1267" height="737" alt="Screenshot 2026-12-09 161521" src="https://github.com/user-attachments/assets/34f0e067-0df0-4f36-9d21-55f1f651d92f" />




## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
