<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <title>For Everthying</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <div class="app">
    <h1>📘 For Everthying</h1>
    <p>Ders çalışmanın eğlenceli hali</p>

    <div class="card">
      <label>Sınıf Seç</label>
      <select id="sinif">
        <option value="9">9. Sınıf</option>
        <option value="10">10. Sınıf</option>
        <option value="11">11. Sınıf</option>
        <option value="12">12. Sınıf</option>
      </select>

      <label>Ders Seç</label>
      <select id="ders">
        <option value="matematik">Matematik</option>
        <option value="fizik">Fizik</option>
        <option value="kimya">Kimya</option>
        <option value="biyoloji">Biyoloji</option>
      </select>

      <button onclick="testeBasla()">Teste Başla 🚀</button>
    </div>

    <div id="testAlani"></div>
  </div>

  <script src="app.js"></script>
</body>
</html> body {
  margin: 0;
  font-family: "Segoe UI", sans-serif;
  background: linear-gradient(135deg, #c9e7ff, #fce1ff);
}

.app {
  text-align: center;
  padding: 20px;
}

h1 {
  color: #4a148c;
}

.card {
  background: white;
  padding: 20px;
  margin: 20px auto;
  width: 280px;
  border-radius: 16px;
  box-shadow: 0 8px 20px rgba(0,0,0,0.15);
}

label {
  display: block;
  margin-top: 10px;
  font-weight: bold;
}

select, button {
  width: 100%;
  padding: 10px;
  margin-top: 8px;
  border-radius: 10px;
  border: none;
}

button {
  background-color: #7b1fa2;
  color: white;
  font-size: 16px;
  cursor: pointer;
}

button:hover {
  background-color: #9c27b0;
}

#testAlani {
  margin-top: 20px;
} function testeBasla() {
  const sinif = document.getElementById("sinif").value;
  const ders = document.getElementById("ders").value;

  document.getElementById("testAlani").innerHTML = `
    <div class="card">
      <h3>${sinif}. Sınıf - ${ders.toUpperCase()}</h3>
      <p>Örnek Soru:</p>
      <p><b>2x + 4 = 10 ise x kaçtır?</b></p>

      <button onclick="cevapKontrol(3)">3</button>
      <button onclick="cevapKontrol(4)">4</button>
      <button onclick="cevapKontrol(5)">5</button>
    </div>
  `;
}

function cevapKontrol(cevap) {
  if (cevap === 3) {
    alert("✅ Doğru! Beyin çalışıyor 😎");
  } else {
    alert("❌ Yanlış ama sıkıntı yok, devam 💪");
  }
}
