[painel-mavro (1).html](https://github.com/user-attachments/files/27576037/painel-mavro.1.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Painel Financeiro Mavro — Controle Total do seu Negócio</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Barlow:wght@400;500;600;700&family=Barlow+Condensed:wght@600;700&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --amarelo: #F5C518;
    --amarelo-escuro: #D4A800;
    --preto: #0A0A0A;
    --preto-card: #111111;
    --preto-borda: #1E1E1E;
    --cinza: #888;
    --cinza-claro: #aaa;
    --branco: #ffffff;
  }

  html { scroll-behavior: smooth; }

  body {
    background: var(--preto);
    color: var(--branco);
    font-family: 'Barlow', sans-serif;
    font-size: 16px;
    line-height: 1.6;
    overflow-x: hidden;
  }

  /* NAVBAR */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    background: rgba(10,10,10,0.92);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--preto-borda);
    display: flex; align-items: center; justify-content: space-between;
    padding: 0 5%;
    height: 60px;
  }
  .nav-logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 22px;
    letter-spacing: 2px;
    color: var(--amarelo);
  }
  .nav-logo span { color: var(--branco); }
  .nav-cta {
    background: var(--amarelo);
    color: var(--preto);
    font-weight: 700;
    font-size: 13px;
    padding: 8px 20px;
    border-radius: 4px;
    text-decoration: none;
    letter-spacing: 0.5px;
    transition: background 0.2s;
  }
  .nav-cta:hover { background: var(--amarelo-escuro); }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: flex; align-items: center;
    padding: 100px 5% 60px;
    position: relative;
    overflow: hidden;
  }
  .hero::before {
    content: '';
    position: absolute; top: -200px; right: -200px;
    width: 700px; height: 700px;
    background: radial-gradient(circle, rgba(245,197,24,0.08) 0%, transparent 65%);
    pointer-events: none;
  }
  .hero-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 60px;
    max-width: 1200px;
    margin: 0 auto;
    width: 100%;
    align-items: center;
  }
  .hero-tag {
    display: inline-block;
    background: rgba(245,197,24,0.12);
    color: var(--amarelo);
    font-size: 12px;
    font-weight: 700;
    letter-spacing: 2px;
    text-transform: uppercase;
    padding: 6px 14px;
    border-radius: 2px;
    margin-bottom: 20px;
    border: 1px solid rgba(245,197,24,0.25);
  }
  .hero h1 {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(52px, 7vw, 88px);
    line-height: 0.95;
    letter-spacing: 1px;
    margin-bottom: 24px;
  }
  .hero h1 em {
    font-style: normal;
    color: var(--amarelo);
    display: block;
  }
  .hero-sub {
    font-size: 18px;
    color: var(--cinza-claro);
    line-height: 1.7;
    margin-bottom: 36px;
    max-width: 480px;
  }
  .hero-sub strong { color: var(--branco); }
  .price-block {
    display: flex; align-items: baseline; gap: 12px;
    margin-bottom: 28px;
  }
  .price-from {
    font-size: 14px;
    color: var(--cinza);
    text-decoration: line-through;
  }
  .price-main {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 52px;
    font-weight: 700;
    color: var(--amarelo);
    line-height: 1;
  }
  .price-label {
    font-size: 13px;
    color: var(--cinza);
    line-height: 1.4;
  }
  .btn-hero {
    display: inline-block;
    background: var(--amarelo);
    color: var(--preto);
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 22px;
    font-weight: 700;
    letter-spacing: 1px;
    padding: 18px 44px;
    border-radius: 4px;
    text-decoration: none;
    transition: all 0.2s;
    margin-bottom: 14px;
    display: block;
    text-align: center;
  }
  .btn-hero:hover {
    background: var(--amarelo-escuro);
    transform: translateY(-2px);
  }
  .guarantee-text {
    font-size: 12px;
    color: var(--cinza);
    text-align: center;
  }
  .guarantee-text span { color: var(--cinza-claro); }

  /* HERO VISUAL */
  .hero-visual {
    position: relative;
  }
  .dashboard-mockup {
    background: var(--preto-card);
    border: 1px solid var(--preto-borda);
    border-radius: 12px;
    padding: 24px;
    position: relative;
  }
  .dash-header {
    display: flex; align-items: center; justify-content: space-between;
    margin-bottom: 20px;
    padding-bottom: 14px;
    border-bottom: 1px solid var(--preto-borda);
  }
  .dash-title {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 13px;
    font-weight: 600;
    letter-spacing: 1px;
    text-transform: uppercase;
    color: var(--cinza);
  }
  .dash-badge {
    background: rgba(245,197,24,0.15);
    color: var(--amarelo);
    font-size: 10px;
    font-weight: 700;
    padding: 3px 8px;
    border-radius: 2px;
    letter-spacing: 1px;
  }
  .dash-cards {
    display: grid; grid-template-columns: 1fr 1fr; gap: 10px;
    margin-bottom: 16px;
  }
  .dash-card {
    background: #181818;
    border: 1px solid var(--preto-borda);
    border-radius: 8px;
    padding: 14px;
  }
  .dash-card-label { font-size: 10px; color: var(--cinza); letter-spacing: 1px; text-transform: uppercase; margin-bottom: 6px; }
  .dash-card-value { font-family: 'Barlow Condensed', sans-serif; font-size: 24px; font-weight: 700; }
  .dash-card-value.green { color: #4ADE80; }
  .dash-card-value.red { color: #F87171; }
  .dash-card-value.yellow { color: var(--amarelo); }
  .dash-card-value.white { color: var(--branco); }
  .dash-bar-label { font-size: 11px; color: var(--cinza); margin-bottom: 8px; }
  .dash-bars { display: flex; flex-direction: column; gap: 6px; }
  .bar-row { display: flex; align-items: center; gap: 8px; }
  .bar-name { font-size: 10px; color: var(--cinza); width: 60px; flex-shrink: 0; }
  .bar-track { flex: 1; height: 6px; background: #1E1E1E; border-radius: 3px; overflow: hidden; }
  .bar-fill { height: 100%; border-radius: 3px; background: var(--amarelo); }
  .bar-val { font-size: 10px; color: var(--cinza-claro); width: 36px; text-align: right; }

  /* FLOATING BADGE */
  .float-badge {
    position: absolute;
    bottom: -16px; right: -16px;
    background: var(--amarelo);
    color: var(--preto);
    font-family: 'Bebas Neue', sans-serif;
    font-size: 13px;
    letter-spacing: 1px;
    padding: 10px 16px;
    border-radius: 8px;
    line-height: 1.3;
    text-align: center;
  }

  /* SECTION BASE */
  section { padding: 80px 5%; }
  .section-inner { max-width: 1100px; margin: 0 auto; }
  .section-tag {
    display: inline-block;
    color: var(--amarelo);
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 3px;
    text-transform: uppercase;
    margin-bottom: 12px;
  }
  .section-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(36px, 5vw, 56px);
    line-height: 1;
    margin-bottom: 16px;
  }
  .section-title em { font-style: normal; color: var(--amarelo); }
  .section-sub {
    font-size: 17px;
    color: var(--cinza-claro);
    max-width: 560px;
    line-height: 1.7;
  }

  /* DOR */
  .dor-section { background: #080808; }
  .dor-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 16px;
    margin-top: 48px;
  }
  .dor-card {
    border: 1px solid #1E1E1E;
    border-radius: 8px;
    padding: 24px;
    position: relative;
    overflow: hidden;
  }
  .dor-card::before {
    content: '';
    position: absolute; top: 0; left: 0; right: 0;
    height: 2px;
    background: var(--amarelo);
    opacity: 0.4;
  }
  .dor-icon { font-size: 28px; margin-bottom: 14px; }
  .dor-card h3 { font-size: 15px; font-weight: 700; margin-bottom: 8px; }
  .dor-card p { font-size: 13px; color: var(--cinza); line-height: 1.6; }

  /* FEATURES */
  .features-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 20px;
    margin-top: 48px;
  }
  .feature-card {
    background: var(--preto-card);
    border: 1px solid var(--preto-borda);
    border-radius: 10px;
    padding: 28px;
    transition: border-color 0.2s;
  }
  .feature-card:hover { border-color: rgba(245,197,24,0.3); }
  .feature-icon {
    width: 42px; height: 42px;
    background: rgba(245,197,24,0.1);
    border-radius: 8px;
    display: flex; align-items: center; justify-content: center;
    font-size: 20px;
    margin-bottom: 16px;
  }
  .feature-card h3 { font-size: 16px; font-weight: 700; margin-bottom: 8px; }
  .feature-card p { font-size: 13px; color: var(--cinza); line-height: 1.6; }

  /* BONUS */
  .bonus-section { background: #080808; }
  .bonus-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 16px;
    margin-top: 48px;
  }
  .bonus-card {
    background: var(--preto-card);
    border: 1px solid var(--preto-borda);
    border-radius: 10px;
    padding: 24px;
    display: flex; flex-direction: column;
  }
  .bonus-tag {
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 2px;
    color: var(--amarelo);
    text-transform: uppercase;
    margin-bottom: 10px;
  }
  .bonus-card h3 { font-size: 15px; font-weight: 700; margin-bottom: 8px; }
  .bonus-card p { font-size: 13px; color: var(--cinza); flex: 1; line-height: 1.6; }
  .bonus-value {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 18px;
    font-weight: 700;
    color: var(--amarelo);
    margin-top: 14px;
    padding-top: 12px;
    border-top: 1px solid var(--preto-borda);
  }

  /* PARA QUEM */
  .paraquem-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 16px;
    margin-top: 48px;
  }
  .check-item {
    display: flex; gap: 14px; align-items: flex-start;
    padding: 16px;
    background: var(--preto-card);
    border: 1px solid var(--preto-borda);
    border-radius: 8px;
  }
  .check-item .icon {
    width: 26px; height: 26px;
    background: rgba(245,197,24,0.12);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 14px;
    flex-shrink: 0;
    margin-top: 2px;
  }
  .check-item p { font-size: 14px; color: var(--cinza-claro); line-height: 1.5; }
  .check-item p strong { color: var(--branco); }

  /* DEPOIMENTOS */
  .depo-section { background: #080808; }
  .depo-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 16px;
    margin-top: 48px;
  }
  .depo-card {
    background: var(--preto-card);
    border: 1px solid var(--preto-borda);
    border-radius: 10px;
    padding: 24px;
  }
  .depo-stars { color: var(--amarelo); font-size: 14px; margin-bottom: 12px; }
  .depo-text { font-size: 14px; color: var(--cinza-claro); line-height: 1.7; margin-bottom: 16px; font-style: italic; }
  .depo-author { display: flex; align-items: center; gap: 10px; }
  .depo-avatar {
    width: 36px; height: 36px; border-radius: 50%;
    background: rgba(245,197,24,0.15);
    display: flex; align-items: center; justify-content: center;
    font-weight: 700; font-size: 14px; color: var(--amarelo);
  }
  .depo-name { font-size: 13px; font-weight: 700; }
  .depo-role { font-size: 12px; color: var(--cinza); }

  /* GARANTIA */
  .garantia-box {
    background: var(--preto-card);
    border: 1px solid rgba(245,197,24,0.2);
    border-radius: 12px;
    padding: 48px;
    display: grid;
    grid-template-columns: auto 1fr;
    gap: 36px;
    align-items: center;
    margin-top: 48px;
  }
  .garantia-icon {
    width: 90px; height: 90px;
    border: 3px solid var(--amarelo);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 36px;
    flex-shrink: 0;
  }
  .garantia-box h3 {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 36px;
    color: var(--amarelo);
    margin-bottom: 8px;
  }
  .garantia-box p { font-size: 15px; color: var(--cinza-claro); line-height: 1.7; }

  /* CTA FINAL */
  .cta-section {
    background: var(--amarelo);
    padding: 80px 5%;
    text-align: center;
  }
  .cta-section .section-tag { color: rgba(0,0,0,0.5); }
  .cta-section .section-title { color: var(--preto); }
  .cta-section .section-sub { color: rgba(0,0,0,0.6); margin: 0 auto 36px; }
  .price-cta {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 64px;
    font-weight: 700;
    color: var(--preto);
    line-height: 1;
    margin-bottom: 8px;
  }
  .price-cta span { font-size: 28px; vertical-align: super; }
  .price-desc { font-size: 14px; color: rgba(0,0,0,0.5); margin-bottom: 32px; }
  .btn-cta-final {
    display: inline-block;
    background: var(--preto);
    color: var(--amarelo);
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 22px;
    font-weight: 700;
    letter-spacing: 1px;
    padding: 20px 56px;
    border-radius: 4px;
    text-decoration: none;
    transition: all 0.2s;
    margin-bottom: 16px;
  }
  .btn-cta-final:hover { opacity: 0.88; transform: translateY(-2px); }
  .cta-guarantee { font-size: 13px; color: rgba(0,0,0,0.5); }

  /* FAQ */
  .faq-list { margin-top: 48px; display: flex; flex-direction: column; gap: 12px; }
  .faq-item {
    background: var(--preto-card);
    border: 1px solid var(--preto-borda);
    border-radius: 8px;
    overflow: hidden;
  }
  .faq-q {
    padding: 20px 24px;
    font-size: 15px;
    font-weight: 600;
    cursor: pointer;
    display: flex; justify-content: space-between; align-items: center;
    user-select: none;
  }
  .faq-q:hover { background: #181818; }
  .faq-q .arrow { color: var(--amarelo); font-size: 18px; transition: transform 0.2s; }
  .faq-a {
    padding: 0 24px;
    font-size: 14px;
    color: var(--cinza-claro);
    line-height: 1.7;
    max-height: 0;
    overflow: hidden;
    transition: max-height 0.3s ease, padding 0.3s;
  }
  .faq-item.open .faq-a { max-height: 200px; padding: 0 24px 20px; }
  .faq-item.open .arrow { transform: rotate(45deg); }

  /* FOOTER */
  footer {
    background: #050505;
    border-top: 1px solid var(--preto-borda);
    padding: 32px 5%;
    text-align: center;
  }
  .footer-logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 24px;
    color: var(--amarelo);
    letter-spacing: 2px;
    margin-bottom: 8px;
  }
  footer p { font-size: 12px; color: var(--cinza); }

  /* STICKY CTA mobile */
  .sticky-cta {
    display: none;
    position: fixed; bottom: 0; left: 0; right: 0;
    background: var(--amarelo);
    padding: 14px 20px;
    z-index: 99;
    text-align: center;
  }
  .sticky-cta a {
    color: var(--preto);
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 18px;
    font-weight: 700;
    text-decoration: none;
    letter-spacing: 0.5px;
  }

  @media (max-width: 768px) {
    .hero-grid { grid-template-columns: 1fr; }
    .hero-visual { display: none; }
    .paraquem-grid { grid-template-columns: 1fr; }
    .garantia-box { grid-template-columns: 1fr; text-align: center; }
    .garantia-icon { margin: 0 auto; }
    .sticky-cta { display: block; }
    body { padding-bottom: 60px; }
  }

  /* ANIMATIONS */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(24px); }
    to   { opacity: 1; transform: translateY(0); }
  }
  .hero-content > * {
    animation: fadeUp 0.6s ease both;
  }
  .hero-content > *:nth-child(1) { animation-delay: 0.1s; }
  .hero-content > *:nth-child(2) { animation-delay: 0.2s; }
  .hero-content > *:nth-child(3) { animation-delay: 0.3s; }
  .hero-content > *:nth-child(4) { animation-delay: 0.4s; }
  .hero-content > *:nth-child(5) { animation-delay: 0.5s; }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="nav-logo">MAVRO<span> FINANÇAS</span></div>
  <a href="https://pay.kiwify.com.br/FUALtCz" class="nav-cta">QUERO O PAINEL →</a>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-grid">
    <div class="hero-content">
      <span class="hero-tag">🚀 Lançamento — Oferta Especial</span>
      <h1>Controle Total <em>Do Seu Negócio</em></h1>
      <p class="hero-sub">
        A planilha que mostra <strong>exatamente onde está indo o seu dinheiro</strong>, quanto você lucrou e em quais dias as vendas bombam — tudo em um painel visual e simples.
      </p>
      <div class="price-block">
        <span class="price-from">R$ 97</span>
        <span class="price-main">R$ 47</span>
        <span class="price-label">acesso<br>imediato</span>
      </div>
      <a href="https://pay.kiwify.com.br/FUALtCz" class="btn-hero">QUERO MEU PAINEL AGORA</a>
      <p class="guarantee-text">🔒 <span>7 dias de garantia</span> · Pagamento seguro · Entrega imediata</p>
    </div>
    <div class="hero-visual">
      <div class="dashboard-mockup">
        <div class="dash-header">
          <span class="dash-title">Painel Financeiro Mavro</span>
          <span class="dash-badge">JULHO 2025</span>
        </div>
        <div class="dash-cards">
          <div class="dash-card">
            <div class="dash-card-label">Total Entradas</div>
            <div class="dash-card-value green">R$ 24.380</div>
          </div>
          <div class="dash-card">
            <div class="dash-card-label">Total Saídas</div>
            <div class="dash-card-value red">R$ 11.240</div>
          </div>
          <div class="dash-card">
            <div class="dash-card-label">Lucro Líquido</div>
            <div class="dash-card-value yellow">R$ 13.140</div>
          </div>
          <div class="dash-card">
            <div class="dash-card-label">Saldo Atual</div>
            <div class="dash-card-value white">R$ 8.650</div>
          </div>
        </div>
        <div class="dash-bar-label">Dias com maior volume de vendas</div>
        <div class="dash-bars">
          <div class="bar-row"><span class="bar-name">Sexta</span><div class="bar-track"><div class="bar-fill" style="width:92%"></div></div><span class="bar-val">R$4.2k</span></div>
          <div class="bar-row"><span class="bar-name">Sábado</span><div class="bar-track"><div class="bar-fill" style="width:78%"></div></div><span class="bar-val">R$3.5k</span></div>
          <div class="bar-row"><span class="bar-name">Quinta</span><div class="bar-track"><div class="bar-fill" style="width:55%"></div></div><span class="bar-val">R$2.8k</span></div>
          <div class="bar-row"><span class="bar-name">Terça</span><div class="bar-track"><div class="bar-fill" style="width:38%"></div></div><span class="bar-val">R$1.9k</span></div>
        </div>
      </div>
      <div class="float-badge">✓ ATUALIZA<br>AUTOMÁTICO</div>
    </div>
  </div>
</section>

<!-- DOR -->
<section class="dor-section">
  <div class="section-inner">
    <span class="section-tag">O Problema</span>
    <h2 class="section-title">Você reconhece <em>isso?</em></h2>
    <p class="section-sub">A maioria dos donos de loja trabalha muito, vende bastante… mas no final do mês o dinheiro simplesmente sumiu.</p>
    <div class="dor-grid">
      <div class="dor-card">
        <div class="dor-icon">😤</div>
        <h3>Vendeu, mas onde foi o dinheiro?</h3>
        <p>Faturamento alto, caixa baixo. Você sabe que entrou dinheiro, mas não sabe pra onde foi.</p>
      </div>
      <div class="dor-card">
        <div class="dor-icon">📊</div>
        <h3>Gestão "no olho"</h3>
        <p>Decide tudo no feeling, sem dados reais. Compra estoque na intuição e torce pra dar certo.</p>
      </div>
      <div class="dor-card">
        <div class="dor-icon">📉</div>
        <h3>Não sabe se está lucrando</h3>
        <p>Sem visão clara do lucro real, fica difícil saber se o negócio está indo bem ou mal.</p>
      </div>
      <div class="dor-card">
        <div class="dor-icon">🗓️</div>
        <h3>Não sabe quando vende mais</h3>
        <p>Perde oportunidades porque não consegue identificar os dias e períodos de maior movimento.</p>
      </div>
    </div>
  </div>
</section>

<!-- FEATURES -->
<section>
  <div class="section-inner">
    <span class="section-tag">O Que Você Recebe</span>
    <h2 class="section-title">Tudo que seu negócio <em>precisa ver</em></h2>
    <p class="section-sub">O Painel Financeiro Mavro concentra todas as informações essenciais num único lugar, de forma visual e simples.</p>
    <div class="features-grid">
      <div class="feature-card">
        <div class="feature-icon">💰</div>
        <h3>Controle de Entradas e Saídas</h3>
        <p>Registre cada venda e gasto. Veja exatamente quanto entrou, quanto saiu e o saldo em tempo real.</p>
      </div>
      <div class="feature-card">
        <div class="feature-icon">📈</div>
        <h3>Lucro Líquido em Destaque</h3>
        <p>Saiba de verdade quanto sobrou no mês, não só o faturamento bruto. Veja se o negócio está positivo ou negativo.</p>
      </div>
      <div class="feature-card">
        <div class="feature-icon">🗓️</div>
        <h3>Mapa de Dias com Mais Venda</h3>
        <p>Descubra em quais dias da semana e do mês seu caixa mais move. Planeje estoque e equipe com dados reais.</p>
      </div>
      <div class="feature-card">
        <div class="feature-icon">🗂️</div>
        <h3>Categorias de Gastos</h3>
        <p>Veja onde seu dinheiro está sendo consumido — fornecedores, aluguel, pessoal, marketing — tudo organizado.</p>
      </div>
      <div class="feature-card">
        <div class="feature-icon">📊</div>
        <h3>Painel Visual Automático</h3>
        <p>Gráficos que se atualizam sozinhos conforme você lança. Sem fórmulas complicadas, sem conhecimento técnico.</p>
      </div>
      <div class="feature-card">
        <div class="feature-icon">⚡</div>
        <h3>Fácil de Usar, Para Qualquer Negócio</h3>
        <p>Criado para donos de loja, mas funciona para qualquer empresário que queira ter controle financeiro de verdade.</p>
      </div>
    </div>
  </div>
</section>

<!-- PARA QUEM É -->
<section style="background:#080808;">
  <div class="section-inner">
    <span class="section-tag">Para Quem É</span>
    <h2 class="section-title">Este painel é <em>pra você</em> se…</h2>
    <div class="paraquem-grid">
      <div class="check-item"><div class="icon">✓</div><p>Você tem uma <strong>loja de roupas</strong> e quer saber exatamente quanto está lucrando todo mês</p></div>
      <div class="check-item"><div class="icon">✓</div><p>Você é <strong>dono de negócio</strong> e está cansado de não entender seus próprios números</p></div>
      <div class="check-item"><div class="icon">✓</div><p>Você quer descobrir <strong>em quais dias vende mais</strong> pra planejar estoque e promoções</p></div>
      <div class="check-item"><div class="icon">✓</div><p>Você quer uma ferramenta <strong>simples e visual</strong>, sem precisar ser especialista em finanças</p></div>
      <div class="check-item"><div class="icon">✓</div><p>Você sente que o <strong>dinheiro some</strong> sem saber para onde foi no fim do mês</p></div>
      <div class="check-item"><div class="icon">✓</div><p>Você quer tomar <strong>decisões com base em dados reais</strong>, não mais no feeling</p></div>
    </div>
  </div>
</section>

<!-- BONUS -->
<section class="bonus-section">
  <div class="section-inner">
    <span class="section-tag">Bônus Exclusivo</span>
    <h2 class="section-title">Leva isso <em>junto</em></h2>
    <p class="section-sub">Além do painel completo, você recebe um material extra especial — liberado automaticamente 7 dias após a sua compra.</p>
    <div style="max-width: 480px; margin-top: 48px;">
      <div class="bonus-card" style="border-color: rgba(245,197,24,0.25);">
        <div class="bonus-tag">🎁 Bônus — liberado em 7 dias</div>
        <h3>Ebook: Sua Loja É Saudável?</h3>
        <p>Descubra como avaliar a saúde financeira da sua loja com indicadores simples e práticos. Saiba exatamente se seu negócio está no caminho certo — ou o que precisa mudar agora.</p>
        <div class="bonus-value">GRÁTIS</div>
      </div>
    </div>
    <p style="margin-top: 16px; font-size: 13px; color: var(--cinza);">⏳ O bônus é liberado automaticamente 7 dias após a confirmação da compra, direto no seu e-mail.</p>
  </div>
</section>

<!-- LANCAMENTO -->
<section>
  <div class="section-inner" style="text-align: center;">
    <span class="section-tag">Produto Novo</span>
    <h2 class="section-title">Seja um dos <em>primeiros</em></h2>
    <p class="section-sub" style="margin: 0 auto 40px;">O Painel Financeiro Mavro está em lançamento. Quem entrar agora garante o menor preço que esse produto vai ter — e ainda ajuda a moldar as próximas atualizações.</p>
    <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 16px; max-width: 800px; margin: 0 auto;">
      <div style="background: var(--preto-card); border: 1px solid var(--preto-borda); border-radius: 10px; padding: 28px 20px;">
        <div style="font-size: 32px; margin-bottom: 10px;">🏷️</div>
        <div style="font-size: 15px; font-weight: 700; margin-bottom: 6px;">Preço de Lançamento</div>
        <div style="font-size: 13px; color: var(--cinza);">R$ 47 apenas durante o lançamento. O preço vai subir em breve.</div>
      </div>
      <div style="background: var(--preto-card); border: 1px solid var(--preto-borda); border-radius: 10px; padding: 28px 20px;">
        <div style="font-size: 32px; margin-bottom: 10px;">⚡</div>
        <div style="font-size: 15px; font-weight: 700; margin-bottom: 6px;">Acesso Imediato</div>
        <div style="font-size: 13px; color: var(--cinza);">Comprou, já tem. O painel chega no seu e-mail na hora.</div>
      </div>
      <div style="background: var(--preto-card); border: 1px solid var(--preto-borda); border-radius: 10px; padding: 28px 20px;">
        <div style="font-size: 32px; margin-bottom: 10px;">🔄</div>
        <div style="font-size: 15px; font-weight: 700; margin-bottom: 6px;">Atualizações Grátis</div>
        <div style="font-size: 13px; color: var(--cinza);">Quem comprar no lançamento recebe todas as melhorias futuras sem pagar nada a mais.</div>
      </div>
    </div>
  </div>
</section>

<!-- GARANTIA -->
<section style="background:#080808;">
  <div class="section-inner">
    <span class="section-tag">Risco Zero</span>
    <h2 class="section-title">Garantia de <em>7 dias</em></h2>
    <div class="garantia-box">
      <div class="garantia-icon">🛡️</div>
      <div>
        <h3>100% do seu dinheiro de volta</h3>
        <p>Compre hoje, use o Painel Financeiro Mavro por 7 dias completos. Se por qualquer motivo você não ficar satisfeito, é só mandar uma mensagem e devolvemos 100% do valor investido. Sem perguntas, sem burocracia. O risco é todo nosso.</p>
      </div>
    </div>
  </div>
</section>

<!-- FAQ -->
<section>
  <div class="section-inner">
    <span class="section-tag">Dúvidas Frequentes</span>
    <h2 class="section-title">Respondendo suas <em>perguntas</em></h2>
    <div class="faq-list">
      <div class="faq-item">
        <div class="faq-q" onclick="toggleFaq(this)">Precisa saber de Excel ou planilhas pra usar? <span class="arrow">+</span></div>
        <div class="faq-a">Não! O painel foi criado pra ser simples. Você só lança os valores e ele calcula e gera os gráficos automaticamente. Se sabe usar o celular, sabe usar o Mavro.</div>
      </div>
      <div class="faq-item">
        <div class="faq-q" onclick="toggleFaq(this)">Funciona só pra loja de roupas? <span class="arrow">+</span></div>
        <div class="faq-a">Não. Apesar de ser ideal para lojistas do varejo de moda, qualquer empresário pode usar. Salão de beleza, restaurante, prestador de serviço — funciona pra qualquer negócio que queira controle financeiro.</div>
      </div>
      <div class="faq-item">
        <div class="faq-q" onclick="toggleFaq(this)">Como recebo o painel após a compra? <span class="arrow">+</span></div>
        <div class="faq-a">Imediatamente! Assim que o pagamento for confirmado, você recebe o link de acesso no e-mail cadastrado na Kiwify. É acesso vitalício.</div>
      </div>
      <div class="faq-item">
        <div class="faq-q" onclick="toggleFaq(this)">Precisa de internet pra usar? <span class="arrow">+</span></div>
        <div class="faq-a">O painel funciona no Google Sheets (necessita internet para abrir e salvar) ou pode ser baixado para Excel e usado offline. A escolha é sua.</div>
      </div>
      <div class="faq-item">
        <div class="faq-q" onclick="toggleFaq(this)">E se eu não gostar? <span class="arrow">+</span></div>
        <div class="faq-a">Você tem 7 dias de garantia total. Se não ficar satisfeito com qualquer coisa, devolvemos 100% do valor. Sem perguntas, sem burocracia.</div>
      </div>
    </div>
  </div>
</section>

<!-- CTA FINAL -->
<section class="cta-section">
  <div class="section-inner" style="text-align:center;">
    <span class="section-tag">Oferta de Lançamento</span>
    <h2 class="section-title" style="max-width:700px;margin:0 auto 16px;">Comece hoje a ter controle real do seu negócio</h2>
    <p class="section-sub">Acesso imediato ao painel + todos os bônus por um investimento único.</p>
    <div style="margin: 28px 0 8px;">
      <div style="font-size:14px;color:rgba(0,0,0,0.5);text-decoration:line-through;margin-bottom:4px;">De R$ 97</div>
      <div class="price-cta"><span>R$</span> 47</div>
    </div>
    <p class="price-desc">Pagamento único · Acesso vitalício · Entrega imediata</p>
    <a href="https://pay.kiwify.com.br/FUALtCz" class="btn-cta-final">QUERO O PAINEL AGORA →</a>
    <p class="cta-guarantee">🔒 Pagamento seguro via Kiwify · 7 dias de garantia total</p>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-logo">MAVRO FINANÇAS</div>
  <p>© 2025 Painel Financeiro Mavro · Todos os direitos reservados</p>
  <p style="margin-top:6px;">Este produto é entregue digitalmente via Kiwify.</p>
</footer>

<!-- STICKY MOBILE -->
<div class="sticky-cta">
  <a href="https://pay.kiwify.com.br/FUALtCz">QUERO O PAINEL — R$ 47 →</a>
</div>

<script>
function toggleFaq(el) {
  const item = el.parentElement;
  item.classList.toggle('open');
}
</script>
</body>
</html>
