# my-trading-tools
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Risk & Position Size Calculator</title>
  <style>
    body {
      font-family: system-ui, -apple-system, sans-serif;
      background: #ffffff;
      color: #111111;
      max-width: 480px;
      margin: 40px auto;
      padding: 20px;
      border: 2px solid #111111;
      border-radius: 10px;
    }
    h1 { font-size: 1.4rem; margin-bottom: 16px; }
    label { display: block; font-weight: 600; margin-top: 12px; font-size: 0.9rem; }
    input, select, button {
      width: 100%;
      padding: 10px;
      margin-top: 6px;
      font-size: 1rem;
      border: 1.5px solid #111;
      border-radius: 6px;
      box-sizing: border-box;
    }
    button {
      background: #111;
      color: #fff;
      font-weight: 700;
      margin-top: 20px;
      cursor: pointer;
    }
    .result {
      margin-top: 20px;
      padding: 14px;
      background: #f5f5f5;
      border: 1.5px solid #111;
      border-radius: 6px;
      font-size: 1rem;
      line-height: 1.6;
    }
  </style>
</head>
<body>
  <h1>Trading Risk & Lot Size Calculator</h1>

  <label for="balance">Account Balance ($)</label>
  <input type="number" id="balance" value="10000" />

  <label for="risk">Risk Per Trade (%)</label>
  <input type="number" id="risk" value="1" step="0.1" />

  <label for="sl">Stop Loss (Points / Pips)</label>
  <input type="number" id="sl" value="20" />

  <label for="pipValue">Value Per Point/Pip per Lot ($)</label>
  <select id="pipValue">
    <option value="10">Forex Standard / Gold 0.1 Lot ($10)</option>
    <option value="1">Gold Micro / MNQ 1 Point ($1 - $2)</option>
    <option value="2">MNQ ($2/point)</option>
    <option value="20">NQ ($20/point)</option>
    <option value="100">XAUUSD Standard Lot ($100/point)</option>
  </select>

  <label for="rr">Target Risk-to-Reward (1 : X)</label>
  <input type="number" id="rr" value="2" step="0.5" />

  <button onclick="calculate()">Calculate Risk</button>

  <div class="result" id="output">Enter your trade details and click Calculate.</div>

  <script>
    function calculate() {
      const balance = parseFloat(document.getElementById('balance').value);
      const riskPct = parseFloat(document.getElementById('risk').value);
      const sl = parseFloat(document.getElementById('sl').value);
      const pipVal = parseFloat(document.getElementById('pipValue').value);
      const rr = parseFloat(document.getElementById('rr').value);

      if (!balance || !riskPct || !sl || !pipVal) {
        document.getElementById('output').innerText = 'Please enter valid numbers.';
        return;
      }

      const riskAmount = (balance * riskPct) / 100;
      const lossPerLot = sl * pipVal;
      const lotSize = riskAmount / lossPerLot;
      const targetProfit = riskAmount * rr;

      document.getElementById('output').innerHTML = `
        <strong>Max Risk ($):</strong> $${riskAmount.toFixed(2)}<br>
        <strong>Recommended Size (Lots/Contracts):</strong> ${lotSize.toFixed(2)}<br>
        <strong>Target Profit (1:${rr}):</strong> $${targetProfit.toFixed(2)}
      `;
    }
  </script>
</body>
</html>
