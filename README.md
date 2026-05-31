
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Решения</title>
<style>
* { margin: 0; padding: 0; box-sizing: border-box; }
body { background: #0f0f0f; color: #fff; font-family: Arial, sans-serif; min-height: 100vh; padding: 20px; }
h1 { text-align: center; margin-bottom: 30px; font-size: 24px; color: #a78bfa; }
textarea { width: 100%; padding: 15px; border-radius: 12px; border: 1px solid #333; background: #1a1a1a; color: #fff; font-size: 16px; height: 120px; resize: none; }
button { width: 100%; padding: 15px; margin-top: 12px; border-radius: 12px; border: none; background: #7c3aed; color: #fff; font-size: 18px; cursor: pointer; }
.card { background: #1a1a1a; border-radius: 12px; padding: 15px; margin-top: 12px; border: 1px solid #333; }
.loading { text-align: center; color: #a78bfa; margin-top: 20px; }
</style>
</head>
<body>
<h1>💡 Найди решение</h1>
<textarea id="question" placeholder="Опиши свою проблему или вопрос..."></textarea>
<button onclick="getSolutions()">Получить варианты решений</button>
<div id="results"></div>
<script>
const API_KEY =AQ.Ab8RN6IJ7QqWdqSOf-ozIz0GK9JIoO26sP6i4FrU2FMeKnYlpg;
async function getSolutions() {
  const q = document.getElementById("question").value;
  if (!q) return alert("Напиши вопрос!");
  document.getElementById("results").innerHTML = '<p class="loading">Думаю...</p>';
  const res = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key=${API_KEY}`, {
    method: "POST",
    headers: {"Content-Type": "application/json"},
    body: JSON.stringify({contents:[{parts:[{text:`Дай 4 креативных варианта решения этой проблемы. Каждый вариант пронумеруй и опиши в 2-3 предложения. Проблема: ${q}`}]}]})
  });
  const data = await res.json();
  const text = data.candidates[0].content.parts[0].text;
  const items = text.split(/\d+\./).filter(x=>x.trim());
  document.getElementById("results").innerHTML = items.map(i=>`<div class="card">${i.trim()}</div>`).join("");
}
</script>
</body>
</html>
