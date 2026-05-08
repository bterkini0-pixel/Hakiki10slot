<!DOCTYPE html><html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Casino Slot Demo</title>  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background: radial-gradient(circle at top, #2b0a3d, #0f0018);
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      color: white;
      overflow: hidden;
    }

    .casino {
      width: 360px;
      background: #1a001f;
      border: 4px solid gold;
      border-radius: 25px;
      padding: 20px;
      box-shadow: 0 0 30px gold;
      text-align: center;
    }

    .title {
      font-size: 32px;
      font-weight: bold;
      color: gold;
      text-shadow: 0 0 10px orange;
      margin-bottom: 20px;
    }

    .balance {
      background: #2c0038;
      padding: 10px;
      border-radius: 12px;
      margin-bottom: 20px;
      font-size: 18px;
    }

    .slot-box {
      display: flex;
      justify-content: center;
      gap: 10px;
      margin-bottom: 25px;
    }

    .reel {
      width: 90px;
      height: 90px;
      background: white;
      border-radius: 15px;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 45px;
      color: black;
      box-shadow: inset 0 0 10px #000;
    }

    .spin-btn {
      width: 100%;
      padding: 14px;
      border: none;
      border-radius: 15px;
      background: linear-gradient(to right, gold, orange);
      font-size: 22px;
      font-weight: bold;
      cursor: pointer;
      transition: 0.2s;
    }

    .spin-btn:hover {
      transform: scale(1.05);
    }

    .result {
      margin-top: 20px;
      font-size: 22px;
      min-height: 30px;
      color: #00ff9d;
      text-shadow: 0 0 10px #00ff9d;
    }

    .footer {
      margin-top: 15px;
      font-size: 12px;
      color: #aaa;
    }
  </style></head>
<body><div class="casino">
  <div class="title">🎰 MEGA SLOT 🎰</div>  <div class="balance">
    Saldo Demo: <span id="saldo">1000</span> Coin
  </div>  <div class="slot-box">
    <div class="reel" id="r1">🍒</div>
    <div class="reel" id="r2">💎</div>
    <div class="reel" id="r3">7️⃣</div>
  </div><button class="spin-btn" onclick="spin()">SPIN</button>

  <div class="result" id="result"></div>  <div class="footer">
    Demo UI HTML • GitHub Pages Ready
  </div>
</div><script>
  const symbols = ["🍒", "🍋", "🍉", "💎", "⭐", "7️⃣"];
  let saldo = 1000;

  function randomSymbol() {
    return symbols[Math.floor(Math.random() * symbols.length)];
  }

  function spin() {
    if (saldo < 50) {
      document.getElementById("result").innerText = "Coin habis";
      return;
    }

    saldo -= 50;

    const r1 = randomSymbol();
    const r2 = randomSymbol();
    const r3 = randomSymbol();

    document.getElementById("r1").innerText = r1;
    document.getElementById("r2").innerText = r2;
    document.getElementById("r3").innerText = r3;

    let hasil = "Coba lagi";

    if (r1 === r2 && r2 === r3) {
      saldo += 500;
      hasil = "🎉 JACKPOT +500 🎉";
    }

    document.getElementById("saldo").innerText = saldo;
    document.getElementById("result").innerText = hasil;
  }
</script></body>
</html>
