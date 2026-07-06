
<html>
<head>
    <title>Simple Calculator</title>
    <style>
        body 
        { font-family: Arial, sans-serif; background-color: #7c7c83; padding: 50px;}
        .container 
        { max-width: 400px; background: white; padding: 20px; border-radius: 8px; box-shadow: 0 0 10px rgba(0,0,0,0.1); }
        .form-group 
        { margin-bottom: 15px; }
        label 
        { display: block; margin-bottom: 5px; font-weight: bold; }
        input 
        { width: 100%; padding: 8px; box-sizing: border-box; border: 1px solid #ccc; border-radius: 4px; }
        button 
        { background-color: #007bff; color: white; border: none; padding: 10px 15px; border-radius: 4px; cursor: pointer; width: 100%; }
        button:hover 
        { background-color: #0056b3; }
        .result 
        { margin-top: 20px; font-size: 1.2em; font-weight: bold; color: #333; }
    </style>
</head>
<body>
    <div>
        <h2>Simple Interest Calculator</h2>
        <div>
            <label for="principal">Principal (P):</label>
            <input type="number" id="principal" placeholder="Enter principal amount">
        </div>
        <div class="form-group">
            <label for="rate">Interest Rate (R %):</label>
            <input type="number" id="rate" placeholder="Enter annual interest rate">
        </div>
        <div>
            <label for="time">Time (N in Years):</label>
            <input type="number" id="time" placeholder="Enter time in years">
        </div>
        <button onclick="calculateSI()">Calculate</button>
        <div class="result" id="result"></div>
    </div>

    <script>
        function calculateSI() {
            const P = parseFloat(document.getElementById('principal').value);
            const R = parseFloat(document.getElementById('rate').value);
            const N = parseFloat(document.getElementById('time').value);
            
            if (isNaN(P) || isNaN(R) || isNaN(N) || P <= 0 || R <= 0 || N <= 0) {
                document.getElementById('result').innerText = "Please enter valid positive numbers.";
                return;
            }
            
            const SI = (P * R * N) / 100;
            document.getElementById('result').innerText = `Simple Interest (SI) = ${SI.toFixed(2)}`;
        }
    </script>
</body>
</html>
