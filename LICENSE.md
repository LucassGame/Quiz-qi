<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Quiz de QI — Teste de Raciocínio</title>
<style>
  :root{
    --bg:#0b0f14;
    --card:#0f1720;
    --muted:#99a0ab;
    --accent:#2dd4ff;
    --glass: rgba(255,255,255,0.03);
    --success: #22c55e;
    --danger:#ef4444;
    --shadow: 0 6px 18px rgba(2,6,23,0.7);
    --radius:14px;
  }
  *{box-sizing:border-box;font-family:Inter, "Segoe UI", Roboto, system-ui, -apple-system;}
  body{
    margin:0;
    background: linear-gradient(180deg, #06080b 0%, #071021 100%);
    color:#e6eef6;
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:32px;
  }
  .container{
    width:100%;
    max-width:980px;
    background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
    border-radius:18px;
    padding:28px;
    box-shadow:var(--shadow);
    border:1px solid rgba(255,255,255,0.03);
  }
  header{
    display:flex;
    align-items:center;
    gap:16px;
    margin-bottom:18px;
  }
  .logo{
    width:64px;
    height:64px;
    border-radius:12px;
    background:linear-gradient(135deg,var(--accent),#7c3aed);
    display:flex;
    align-items:center;
    justify-content:center;
    font-weight:700;
    color:#00121a;
    box-shadow: 0 6px 20px rgba(45,212,255,0.08);
  }
  h1{margin:0;font-size:20px;}
  p.lead{margin:0;color:var(--muted);font-size:13px;}
  .progress{
    height:12px;
    background:rgba(255,255,255,0.03);
    border-radius:999px;
    overflow:hidden;
    margin:18px 0;
  }
  .progress > i{
    display:block;
    height:100%;
    background: linear-gradient(90deg,var(--accent), #60a5fa);
    width:0%;
    transition:width .35s ease;
  }
  form.quiz{
    display:grid;
    gap:12px;
  }
  .question{
    background:var(--card);
    padding:14px;
    border-radius:12px;
    border:1px solid rgba(255,255,255,0.02);
  }
  .q-num{font-weight:600;color:var(--accent);}
  .q-text{font-size:15px;margin:0 0 8px 0}
  .options{display:flex;flex-direction:column;gap:8px}
  label.option{
    display:flex;align-items:center;gap:12px;
    padding:10px;border-radius:10px;
    background:var(--glass);
    cursor:pointer;
  }
  input[type="radio"]{accent-color:var(--accent)}
  .small{font-size:13px;color:var(--muted)}
  .controls{
    display:flex;justify-content:space-between;align-items:center;margin-top:14px;gap:12px;
  }
  button.primary{
    background: linear-gradient(90deg,var(--accent), #60a5fa);
    border:none;padding:10px 16px;border-radius:10px;font-weight:700;color:#00121a;
    cursor:pointer;
  }
  button.ghost{
    background:transparent;border:1px solid rgba(255,255,255,0.04);
    padding:10px 14px;border-radius:10px;color:var(--muted);
    cursor:pointer;
  }
  .footer-note{font-size:12px;color:var(--muted);margin-top:12px}
  .result{display:none;margin-top:16px;padding:14px;border-radius:12px;}
  .modal-backdrop{position:fixed;inset:0;background:rgba(0,0,0,0.6);display:none;align-items:center;justify-content:center;z-index:60}
  .modal{width:100%;max-width:520px;background:#08101a;padding:18px;border-radius:14px;border:1px solid rgba(255,255,255,0.03)}
  .pix-row{display:flex;gap:12px;align-items:center}
  .pix-key{background:rgba(255,255,255,0.02);padding:12px;border-radius:10px;flex:1;word-break:break-all}
</style>
</head>

<body>
  <div class="container">
    <header>
      <div class="logo">QI</div>
      <div>
        <h1>Quiz de QI — Teste rápido</h1>
        <p class="lead">30 perguntas de raciocínio lógico, percepção e matemática.</p>
      </div>
    </header>

    <div class="progress"><i id="progbar"></i></div>
    <form id="quizForm" class="quiz"></form>

    <div class="controls">
      <div class="small">Progresso: <span id="progressText">0/30</span></div>
      <div>
        <button id="resetBtn" class="ghost" type="button">Resetar</button>
        <button id="submitBtn" class="primary" type="button">Pagar R$1,00 via PIX</button>
      </div>
    </div>

    <section id="resultSection" class="result"></section>
  </div>

  <!-- PIX Modal -->
  <div id="pixModal" class="modal-backdrop">
    <div class="modal">
      <h3>Pagar R$1,00 via PIX (Nubank)</h3>
      <p class="small">Use a chave abaixo no seu app do Nubank e clique em <b>“Já paguei”</b> após enviar.</p>
      <div class="pix-row">
        <div class="pix-key" id="pixKey">75991541873</div>
        <button id="copyPix" class="ghost" type="button">Copiar</button>
      </div>
      <button id="paidBtn" class="primary" type="button">Já paguei — liberar resultado</button>
    </div>
  </div>

<script>
const questions = [
  { q: "Quantos lados tem um hexágono?", a: ["5", "6", "8", "7"], c: 1 },
  { q: "Qual o próximo número da sequência: 2, 4, 8, 16, ?", a: ["18", "20", "32", "24"], c: 2 },
  { q: "Se João tem 3 maçãs e come 1, quantas sobram?", a: ["1", "2", "3", "4"], c: 1 },
];

const form = document.getElementById("quizForm");
const resultSection = document.getElementById("resultSection");
const progressBar = document.getElementById("progbar");
const progressText = document.getElementById("progressText");
const pixModal = document.getElementById("pixModal");
const copyPix = document.getElementById("copyPix");
const paidBtn = document.getElementById("paidBtn");
const PIX_KEY = "75991541873"; // sua chave Nubank

function renderQuiz() {
  form.innerHTML = "";
  questions.forEach((q, i) => {
    const div = document.createElement("div");
    div.className = "question";
    div.innerHTML = `
      <div class="q-num">Pergunta ${i+1}</div>
      <div class="q-text">${q.q}</div>
      <div class="options">
        ${q.a.map((opt, j) => `
          <label class="option">
            <input type="radio" name="q${i}" value="${j}"> ${opt}
          </label>`).join("")}
      </div>`;
    form.appendChild(div);
  });
}
renderQuiz();

document.getElementById("submitBtn").onclick = () => {
  pixModal.style.display = "flex";
};
document.getElementById("resetBtn").onclick = () => {
  form.reset();
  progressBar.style.width = "0%";
  progressText.textContent = "0/30";
  resultSection.style.display = "none";
};

copyPix.onclick = () => {
  navigator.clipboard.writeText(PIX_KEY);
  copyPix.textContent = "Copiado!";
  setTimeout(() => (copyPix.textContent = "Copiar"), 2000);
};

paidBtn.onclick = () => {
  pixModal.style.display = "none";
  showResult();
};

function showResult() {
  let score = 0;
  questions.forEach((q, i) => {
    const answer = form.querySelector(`input[name=q${i}]:checked`);
    if (answer && parseInt(answer.value) === q.c) score++;
  });
  const percent = Math.round((score / questions.length) * 100);
  resultSection.style.display = "block";
  resultSection.style.background = "var(--card)";
  resultSection.innerHTML = `
    <h3>Seu resultado:</h3>
    <p>Você acertou <b>${score}</b> de ${questions.length} perguntas (<b>${percent}%</b> de acertos).</p>
    <p>Parabéns! 🎉</p>`;
}
</script>
</body>
</html>
