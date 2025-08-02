<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF‑8" />
  <meta name="viewport" content="width=device‑width,initial-scale=1" />
  <title>Hambúrguer do Amor – Última Chance!</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&family=Pacifico&display=swap" rel="stylesheet" />
  <style>
    /* ======== Variáveis de tema ======== */
    :root {
      --cor-vermelho: #E63946;
      --cor-rosa: #F15BB5;
      --cor-preto: #1D1E22;
      --cor-verde: #A8DADC;
      --fonte-titulo: 'Pacifico', cursive;
      --fonte-corpo: 'Poppins', sans-serif;
    }
    /* ======== Reset básico ======== */
    * { margin:0; padding:0; box-sizing:border-box; }
    html { scroll-behavior: smooth; }
    body {
      font-family: var(--fonte-corpo);
      color: var(--cor-preto);
      background: #FFF;
      line-height: 1.6;
    }
    a { text-decoration:none; color: inherit; }
    button { cursor: pointer; }
    img { max-width:100%; display:block; }
    /* ======== Header ======== */
    header {
      padding: 20px;
      text-align: center;
      font-family: var(--fonte-titulo);
      color: #FFF;
      background: radial-gradient(circle at top left, var(--cor-rosa), var(--cor-vermelho));
    }
    header h1 { font-size: 2.8rem; }
    header p { margin-top: 5px; font-size: 1.2rem; }
    /* ======== Seção Home ======== */
    .promo {
      padding: 40px 16px;
      text-align: center;
    }
    .promo img {
      width: 320px;
      margin: 0 auto;
      box-shadow: 0 0 20px rgba(0,0,0,0.2);
      border-radius: 16px;
    }
    .promo h2 {
      font-size: 2rem;
      font-family: var(--fonte-titulo);
      margin-top: 20px;
    }
    .promo p {
      margin-top: 10px;
      color: var(--cor-vermelho);
      font-weight: bold;
      font-size: 1.25rem;
    }
    .promo .countdown {
      margin: 20px auto;
      font-size: 2.5rem;
      color: var(--cor-preto);
      font-weight: 600;
    }
    .promo button {
      margin: 20px auto;
      background: var(--cor-vermelho);
      color: #FFF;
      border: none;
      padding: 16px 32px;
      font-size: 1.2rem;
      border-radius: 8px;
      box-shadow: 0 4px 6px rgba(0,0,0,0.15);
    }
    /* ======== Modal de pedido ======== */
    .modal {
      position: fixed;
      left:0; top:0;
      width:100%; height:100%;
      background: rgba(0,0,0,0.6);
      display:none;
      justify-content: center;
      align-items: center;
      z-index:10;
    }
    .modal .modal-content {
      background: #FFF;
      border-radius: 12px;
      width: 90%; max-width: 400px;
      padding: 24px;
      position: relative;
    }
    .modal .close {
      position: absolute;
      top:8px; right:12px;
      font-size: 1.2rem; font-weight: bold;
      cursor: pointer;
    }
    .modal form {
      display: flex;
      flex-direction: column;
      gap: 14px;
    }
    .modal form input {
      padding:12px;
      font-size: 1rem;
      border: 2px solid var(--cor-verde);
      border-radius: 6px;
    }
    .modal form button {
      background: var(--cor-vermelho);
      color: #FFF;
      border: none;
      padding:14px;
      font-size: 1.1rem;
      border-radius: 6px;
    }
    /* ======== Sobre / Cardápio / Contato ======== */
    section {
      padding: 40px 16px;
      margin-top: 20px;
    }
    section h2 {
      font-size: 2rem;
      text-align: center;
      font-family: var(--fonte-titulo);
      color: var(--cor-vermelho);
    }
    section p {
      max-width: 800px;
      margin: 16px auto;
      font-size: 1.1rem;
    }
    .menu‑item {
      border: 2px solid var(--cor-rosa);
      border-radius: 10px;
      overflow:hidden;
      margin: 24px auto;
      max-width: 500px;
    }
    .menu‑item img {
      width: 100%;
      display:block;
    }
    .menu‑item .info {
      padding: 16px;
      background: #FFF;
    }
    .menu‑item .info h3 {
      color: var(--cor-preto);
      font-size: 1.5rem;
      margin-bottom: 8px;
    }
    .menu‑item .info p {
      font-size: 1rem;
      margin-bottom: 14px;
    }
    .menu‑item .info button {
      width: 100%;
      background: var(--cor-vermelho);
      color: #FFF;
      padding: 12px;
      font-size: 1.1rem;
      border:none;
      border-radius:6px;
    }
    /* ======== Formulário de contato ======== */
    form#contato‑form {
      max-width: 400px;
      margin: 24px auto;
      display:flex;
      flex-direction:column;
      gap: 14px;
    }
    form#contato‑form input, form#contato‑form textarea {
      padding: 14px;
      font-size:1rem;
      border: 2px solid var(--cor-preto);
      border-radius: 6px;
      width:100%;
    }
    form#contato‑form button {
      background: var(--cor-vermelho);
      color: #FFF;
      padding:14px;
      font-size:1.1rem;
      border:none;
      border-radius:6px;
    }
    /* ======== Footer ======== */
    footer {
      background: var(--cor-preto);
      color: #FFF;
      text-align: center;
      padding: 16px;
      font-size: 0.9rem;
    }
    footer a { color: var(--cor-rosa); }
    /* ======== Social fixes ======== */
    .social‑bar {
      position: fixed;
      right:16px; bottom:16px;
      display:flex;
      flex-direction: column;
      gap: 12px;
      z-index: 20;
    }
    .social‑bar a {
      display:inline-block;
      width: 44px; height:44px;
      background: var(--cor-rosa);
      border-radius:50%;
      color:#FFF;
      font-size:1.5rem;
      line-height:44px;
      text-align:center;
      text-decoration:none;
    }
    /* ======== Responsividade ======== */
    @media (min-width: 768px) {
      .promo img { width: 480px; }
      .promo h2 { font-size: 2.5rem; }
      .promo .countdown { font-size: 3rem; }
    }
  </style>
</head>
<body>

  <!-- header -->
  <header>
    <h1>Hambúrguer do Amor</h1>
    <p>Última chance: a promoção termina logo!</p>
  </header>

  <!-- Home / Promo -->
  <section class="promo">
    <!-- imagem hipotética do produto -->
    <img src="https://via.placeholder.com/480x320.png?text=Hamburguer+do+Amor" alt="Hambúrguer do Amor">
    <h2>Peça seu Amor</h2>
    <p>Só até o final do estoque! 🍎💕</p>
    <div id="timer" class="countdown">00:00:00</div>
    <button id="pedidoBtn">QUERO MINHA MORDIDA</button>
  </section>

  <!-- Sobre -->
  <section id="sobre">
    <h2>O Amor em Forma de Hambúrguer</h2>
    <p>O Hambúrguer do Amor é a união do seu burger artesanal favorito com a doçura da maçã do amor — uma explosão de sabor que marca seu coração (e seu feed). Feito para quem ama com fome, é a combinação perfeita entre textura, cor e emoção juvenil. 🍔🍎💘</p>
  </section>

  <!-- Cardápio -->
  <section id="cardapio">
    <h2>Nosso Cardápio</h2>

    <div class="menu‑item">
      <img src="https://via.placeholder.com/480x240.png?text=Clássico+do+Amor" alt="Clássico do Amor">
      <div class="info">
        <h3>Clássico do Amor</h3>
        <p>Hambúrguer bovino grelhado, queijo cheddar, molho de maçã do amor artesanal, pão de brioche rosa com açúcar escarlate.</p>
        <button class="itemPedidoBtn">Pedir esse agora</button>
      </div>
    </div>

    <div class="menu‑item">
      <img src="https://via.placeholder.com/480x240.png?text=Dueto+Doce‑Picante" alt="Dueto Doce‑Picante">
      <div class="info">
        <h3>Dueto Doce‑Picante</h3>
        <p>Carne com blend especial, jalapeño grelhado, geleia de maçã do amor com pimenta rosa e pão sakura levemente tostado.</p>
        <button class="itemPedidoBtn">Pedir esse agora</button>
      </div>
    </div>

  </section>

  <!-- Contato -->
  <section id="contato">
    <h2>Entre em Contato</h2>
    <p>Tem dúvidas? Deseja pedir um combo diferente? Manda um oi!</p>
    <form id="contato‑form">
      <input type="text" name="nome" placeholder="Seu nome" required>
      <input type="email" name="email" placeholder="E-mail" required>
      <textarea name="mensagem" rows="4" placeholder="Sua mensagem..."></textarea>
      <button type="submit">Enviar Mensagem</button>
    </form>
  </section>

  <!-- modal -->
  <div class="modal" id="modal">
    <div class="modal-content">
      <span class="close" id="modalClose">&times;</span>
      <h3>Aproveite!❤</h3>
      <form id="pedidoForm">
        <input type="text" name="nomePedido" placeholder="Seu nome" required>
        <input type="tel" name="contato" placeholder="WhatsApp (ex: 11 9 9999‑9999)" required>
        <button type="submit">Conclusão →</button>
      </form>
    </div>
  </div>

  <!-- Social bar -->
  <div class="social‑bar">
    <a href="#" title="Instagram">I</a>
    <a href="#" title="TikTok">T</a>
    <a href="#" title="Twitter">X</a>
  </div>

  <!-- Footer -->
  <footer>
    © 2025 Hambúrguer do Amor • Domínio fictício • #HamburguerDoAmorAgora
  </footer>

  <!-- JavaScript para interatividade -->
  <script>
    // CONTADOR REGRESSIVO
    const finalDate = new Date(Date.now() + 1000*60*45); // 45 minutos daqui (ajuste conforme precisar)
    const timerEl = document.getElementById('timer');
    const updateTimer = () => {
      const now = new Date();
      const diff = finalDate - now;
      if (diff <= 0) {
        timerEl.textContent = "00:00:00";
        clearInterval(intervalo);
      } else {
        const hrs = String(Math.floor(diff / 3600000)).padStart(2, '0');
        const mins = String(Math.floor(diff % 3600000 / 60000)).padStart(2, '0');
        const secs = String(Math.floor(diff % 60000 / 1000)).padStart(2, '0');
        timerEl.textContent = `${hrs}:${mins}:${secs}`;
      }
    };
    const intervalo = setInterval(updateTimer, 1000);
    updateTimer();

    // Modal de pedido
    const modal = document.getElementById('modal');
    const pedidoBtns = document.querySelectorAll('#pedidoBtn, .itemPedidoBtn');
    pedidoBtns.forEach(btn => btn.addEventListener('click', () => modal.style.display = 'flex'));
    document.getElementById('modalClose').addEventListener('click', () => modal.style.display = 'none');
    window.addEventListener('click', e => {
      if (e.target === modal) modal.style.display = 'none';
    });

    // Mock submit
    document.getElementById('pedidoForm').addEventListener('submit', e => {
      e.preventDefault();
      alert('Pedido recebido! 🎉 Obrigado por pedir seu Hambúrguer do Amor.');
      modal.style.display = 'none';
    });
    document.getElementById('contato‑form').addEventListener('submit', e => {
      e.preventDefault();
      alert('Obrigado pela sua mensagem! Em breve retornamos :)');
    });
  </script>
</body>
</html>
