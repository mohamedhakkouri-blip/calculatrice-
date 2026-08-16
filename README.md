<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calculatrice Moderne</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="calculator">
        <!-- Écran de la calculatrice -->
        <input type="text" id="display" readonly value="0">

        <!-- Pavé tactile / Boutons -->
        <div class="buttons">
            <button class="btn action" onclick="clearDisplay()">C</button>
            <button class="btn action" onclick="deleteChar()">⌫</button>
            <button class="btn operator" onclick="appendValue('/')">/</button>
            <button class="btn operator" onclick="appendValue('*')">×</button>

            <button class="btn" onclick="appendValue('7')">7</button>
            <button class="btn" onclick="appendValue('8')">8</button>
            <button class="btn" onclick="appendValue('9')">9</button>
            <button class="btn operator" onclick="appendValue('-')">-</button>

            <button class="btn" onclick="appendValue('4')">4</button>
            <button class="btn" onclick="appendValue('5')">5</button>
            <button class="btn" onclick="appendValue('6')">6</button>
            <button class="btn operator" onclick="appendValue('+')">+</button>

            <button class="btn" onclick="appendValue('1')">1</button>
            <button class="btn" onclick="appendValue('2')">2</button>
            <button class="btn" onclick="appendValue('3')">3</button>
            <button class="btn equal" onclick="calculate()">=</button>

            <button class="btn zero" onclick="appendValue('0')">0</button>
            <button class="btn" onclick="appendValue('.')">.</button>
        </div>
    </div>

    <script src="script.js"></script>
    * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    background: linear-gradient(135deg, #74b9ff, #a29bfe);
}

.calculator {
    background: #ffffff;
    padding: 20px;
    border-radius: 20px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
    width: 320px;
}

#display {
    width: 100%;
    height: 60px;
    background: #f1f2f6;
    border: none;
    border-radius: 10px;
    font-size: 24px;
    text-align: right;
    padding: 10px 15px;
    margin-bottom: 20px;
    color: #2f3542;
}

.buttons {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
}

.btn {
    padding: 15px;
    font-size: 18px;
    cursor: pointer;
    border: none;
    border-radius: 10px;
    background: #f1f2f6;
    color: #2f3542;
    transition: background 0.2s, transform 0.1s;
}

.btn:hover {
    background: #dfe4ea;
}

.btn:active {
    transform: scale(0.95);
}

.btn.operator {
    background: #ff7675;
    color: white;
}

.btn.operator:hover {
    background: #d63031;
}

.btn.action {
    background: #ffeaa7;
    color: #d63031;
}

.btn.action:hover {
    background: #fdcb6e;
}

.btn.equal {
    background: #00b894;
    color: white;
    grid-row: span 2;
    height: 100%;
}

.btn.equal:hover {
    background: #00cec9;
}

.btn.zero {
    grid-column: span 2;
}
</body>
</html>
