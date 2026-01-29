# for-everthying
const yaziliTarihi = new Date("2026-03-20");  function kalanGun() {   const bugun = new Date();   const fark = yaziliTarihi - bugun;   return Math.ceil(fark / (1000 * 60 * 60 * 24)); }  document.getElementById("gunluk-mesaj").innerText =   "⏳ Yazılıya " + kalanGun() + " gün kaldı!";
body {
  background: #f8f9fa;
  font-family: Arial, sans-serif;
  padding: 16px;
}

h1 {
  color: #4a8f7b;
}

.card {
  background: white;
  padding: 12px;
  border-radius: 14px;
  margin-bottom: 10px;
  box-shadow: 0 6px 12px rgba(0,0,0,0.08);
}
<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <title>For Everthying</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>📘 For Everthying</h1>
  <p id="gunluk-mesaj"></p>

  <div class="card">Matematik</div>
  <div class="card">Fizik</div>
  <div class="card">Kimya</div>

  <script src="app.js"></script>
</body>
</html>
