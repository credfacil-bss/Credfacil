<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CredFácil - Empréstimo Pessoal</title>
<style>
  body { margin:0; font-family: Arial, sans-serif; }
  header { background:#0066cc; color:white; padding:20px; text-align:center; }
  header h1 { margin:0; }
  nav { text-align:center; margin-top:10px; }
  nav a { color:white; margin:0 15px; text-decoration:none; font-weight:bold; }
  section { padding:50px 20px; }
  .banner { background:#28a745; color:white; text-align:center; padding:100px 20px; }
  .banner h2 { font-size:2.5em; margin-bottom:20px; }
  .banner button { background:white; color:#28a745; padding:15px 30px; font-size:1em; border:none; border-radius:8px; cursor:pointer; }
  .section-title { text-align:center; margin-bottom:40px; font-size:2em; color:#0066cc; }
  .cards { display:flex; flex-wrap:wrap; justify-content:center; gap:20px; }
  .card { background:#f9f9f9; padding:20px; border-radius:10px; width:300px; text-align:center; box-shadow:0 4px 6px rgba(0,0,0,0.1); }
  .card h3 { color:#28a745; }
  .contact-form { max-width:500px; margin:auto; display:flex; flex-direction:column; gap:10px; }
  .contact-form input, .contact-form textarea { padding:10px; border-radius:5px; border:1px solid #ccc; width:100%; }
  .contact-form button { background:#0066cc; color:white; padding:12px; border:none; border-radius:5px; cursor:pointer; }
  footer { background:#0066cc; color:white; text-align:center; padding:20px; }
  /* Bot styles */
  #credBot { position:fixed; bottom:20px; right:20px; width:350px; max-width:90%; font-family:Arial,sans-serif; z-index:1000; }
  #credBotHeader { background-color:#0066cc; color:white; padding:15px; border-top-left-radius:10px; border-top-right-radius:10px; cursor:pointer; }
  #credBotBody { display:none; background-color:#f9f9f9; border:1px solid #0066cc; border-top:none; border-bottom-left-radius:10px; border-bottom-right-radius:10px; max-height:400px; overflow-y:auto; padding:10px; }
  .message { margin:10px 0; padding:10px; border-radius:10px; }
  .bot { background-color:#e1f0ff; text-align:left; }
  .user { background-color:#d4edda; text-align:right; }
  input#userInput { width:80%; padding:8px; margin-top:5px; }
  button.botButton { padding:8px 12px; margin-top:5px; background-color:#0066cc; color:white; border:none; cursor:pointer; border-radius:5px; }
  @media(max-width:768px){ .cards{ flex-direction:column; align-items:center; } }
</style>
</head>
<body>

<!-- Header -->
<header>
  <h1>CredFácil</h1>
  <nav>
    <a href="#sobre">Sobre</a>
    <a href="#servicos">Serviços</a>
    <a href="#como-funciona">Como Funciona</a>
    <a href="#simulacao">Simulação</a>
    <a href="#contato">Contato</a>
  </nav>
</header>

<!-- Banner -->
<section class="banner">
  <h2>💰 Simule seu Empréstimo Pessoal em Minutos!</h2>
  <button onclick="document.getElementById('simulacao').scrollIntoView({behavior:'smooth'})">Simule Agora</button>
</section>

<!-- Sobre -->
<section id="sobre">
  <h2 class="section-title">Sobre a CredFácil</h2>
  <p style="max-width:700px;margin:auto;text-align:center;">
    A CredFácil é especialista em empréstimos pessoais com condições flexíveis e atendimento rápido. 
    Nosso objetivo é facilitar sua vida financeira com segurança e transparência.
  </p>
</section>

<!-- Serviços -->
<section id="servicos">
  <h2 class="section-title">Nossos Serviços</h2>
  <div class="cards">
    <div class="card"><h3>Empréstimo Pessoal</h3><p>Parcelas flexíveis e aprovação rápida.</p></div>
    <div class="card"><h3>Crédito Consignado</h3><p>Condições especiais para aposentados, pensionistas e servidores.</p></div>
    <div class="card"><h3>Parcelamento Flexível</h3><p>Escolha o número de parcelas que cabe no seu orçamento.</p></div>
    <div class="card"><h3>Simulação Online</h3><p>Faça sua simulação em minutos e descubra o valor das parcelas.</p></div>
  </div>
</section>

<!-- Como Funciona -->
<section id="como-funciona">
  <h2 class="section-title">Como Funciona</h2>
  <div class="cards">
    <div class="card"><h3>1. Escolha o Valor e Prazo</h3><p>Informe o valor do empréstimo e o número de parcelas.</p></div>
    <div class="card"><h3>2. Preencha Seus Dados</h3><p>Simule online e informe seus dados para análise.</p></div>
    <div class="card"><h3>3. Pague a Entrada</h3><p>Entrada de R$50 para prosseguir com a aprovação.</p></div>
    <div class="card"><h3>4. Receba o Valor</h3><p>Após aprovação, o valor cai direto na sua conta.</p></div>
  </div>
</section>

<!-- Depoimentos -->
<section id="depoimentos">
  <h2 class="section-title">Depoimentos</h2>
  <div class="cards">
    <div class="card"><p>“A CredFácil me ajudou a organizar minhas finanças. Processo rápido e seguro!”</p><strong>- Cliente Satisfeito</strong></div>
    <div class="card"><p>“Simples, rápido e confiável. Recomendo a todos que precisam de empréstimo.”</p><strong>- Cliente Feliz</strong></div>
  </div>
</section>

<!-- Simulação / Bot -->
<section id="simulacao">
  <h2 class="section-title">Simule seu Empréstimo</h2>
  <p style="text-align:center;">Use o chat interativo para simular e solicitar seu empréstimo rapidamente.</p>

  <!-- Bot CredFácil -->
  <div id="credBot">
    <div id="credBotHeader">💬 Simule seu Empréstimo</div>
    <div id="credBotBody">
      <div id="chat"></div>
      <div id="inputArea" style="display:none;">
        <input type="text" id="userInput" placeholder="Digite aqui...">
        <button onclick="sendMessage()" class="botButton">Enviar</button>
      </div>
    </div>
  </div>
</section>

<!-- Contato -->
<section id="contato">
  <h2 class="section-title">Contato</h2>
  <form class="contact-form">
    <input type="text" placeholder="Nome" required>
    <input type="email" placeholder="E-mail" required>
    <input type="tel" placeholder="Telefone" required>
    <textarea placeholder="Mensagem" rows="4"></textarea>
    <button type="submit">Enviar</button>
  </form>
  <p style="text-align:center;margin-top:10px;">WhatsApp: <a href="https://wa.me/5599999999999" target="_blank" style="color:#28a745;">Clique aqui para conversar</a></p>
</section>

<!-- Rodapé -->
<footer>
  <p>© 2025 CredFácil. Todos os direitos reservados.</p>
  <p><a href="#" style="color:white;">Política de Privacidade</a></p>
</footer>

<!-- Bot JS -->
<script>
const chat = document.getElementById('chat');
const inputArea = document.getElementById('inputArea');
const userInput = document.getElementById('userInput');
let step = 0;
let simData = {};

document.getElementById('credBotHeader').onclick = () => {
  const body = document.getElementById('credBotBody');
  body.style.display = body.style.display === 'none' ? 'block' : 'none';
  if(step === 0) startBot();
};

function addMessage(msg, sender) {
  const div = document.createElement('div');
  div.className = 'message ' + sender;
  div.innerHTML = msg;
  chat.appendChild(div);
  chat.scrollTop = chat.scrollHeight;
}

function startBot() {
  step = 1;
  addMessage("Olá! Sou o assistente da CredFácil. Vamos simular seu empréstimo 💰", "bot");
  setTimeout(() => addMessage("Qual valor você deseja solicitar? (R$500 a R$10.000)", "bot"), 500);
  inputArea.style.display = 'block';
}

function sendMessage() {
  const val = userInput.value.trim();
  if(!val) return;
  addMessage(val, "user");

  if(step === 1) {
    let amount = parseFloat(val.replace(',', '.'));
    if(isNaN(amount) || amount < 500 || amount > 10000) {
      addMessage("Por favor, insira um valor entre R$500 e R$10.000.", "bot");
    } else {
      simData.amount = amount;
      step++;
      setTimeout(() => addMessage("Em quantas parcelas deseja pagar? (1 a 36)", "bot"), 500);
    }
  } else if(step === 2) {
    let months = parseInt(val);
    if(isNaN(months) || months < 1 || months > 36) {
      addMessage("Por favor, insira um número válido de parcelas (1 a 36).", "bot");
    } else {
      simData.months = months;
      step++;
      setTimeout(() => addMessage("Qual seu tipo de cliente? (Assalariado, Aposentado, Autônomo)", "bot"), 500);
    }
  } else if(step === 3) {
    simData.clientType = val;
    step++;
    setTimeout(showSimulation, 500);
  }
  userInput.value = '';
}

function showSimulation() {
  let amount = simData.amount;
  let months = simData.months;
  let installment = (amount / months).toFixed(2);
  addMessage(`Simulação concluída: R$${amount} em ${months}x de R$${installment} 📝`, "bot");
  setTimeout(() => addMessage("Para prosseguir com o empréstimo, é necessário pagar uma entrada de R$50.", "bot"), 500);
  setTimeout(showPaymentButton, 1000);
}

function showPaymentButton() {
  const btnDiv = document.createElement('div');
  btnDiv.innerHTML = `<button onclick="goToPayment()" class="botButton">Pagar Entrada R$50</button>`;
  chat.appendChild(btnDiv);
  chat.scrollTop = chat.scrollHeight;
}

function goToPayment() {
  // Substitua pelo link da página de pagamento da entrada
  window.open('00020126580014br.gov.bcb.pix01368e0bb928-b325-414c-8a57-db9693bad092520400005303986540550.005802BR5925JOSE BERNARDO BORBA BRUTT6009Sao Paulo62290525REC68E68B779DF4590689431663049548', '_blank');
  setTimeout(() => {
    const btnDiv = document.createElement('div');
    btnDiv.innerHTML = `<button onclick="goToWhatsApp()" class="botButton">Ir para WhatsApp e finalizar empréstimo</button>`;
    chat.appendChild(btnDiv);
    chat.scrollTop = chat.scrollHeight;
  }, 500);
}

function goToWhatsApp() {
  // Substitua pelo número do WhatsApp da CredFácil
  window.open('https://wa.me/55991399722', '_blank');
}
</script>

</body>
</html>
