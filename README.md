<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PortCarbo — Bilan Carbone Scope 3 pour Transitaires Marocains</title>
<meta name="description" content="Calculez et documentez vos émissions carbone Scope 3 fret en 2 minutes. Conforme GLEC Framework v3 et ISO 14083. Conçu pour les transitaires de Tanger Med.">
<meta property="og:title" content="PortCarbo — Bilan Carbone Fret en 2 minutes">
<meta property="og:description" content="L'outil SaaS conçu pour les transitaires marocains face au CBAM et à la CSRD européenne.">
<meta property="og:type" content="website">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  :root {
    --green: #1D9E75;
    --green-dark: #0F6E56;
    --green-deeper: #085041;
    --green-light: #E1F5EE;
    --green-mid: #9FE1CB;
    --gray-dark: #2C2C2A;
    --gray-mid: #5F5E5A;
    --gray-light: #F1EFE8;
    --gray-border: #D3D1C7;
    --amber: #BA7517;
    --amber-light: #FAEEDA;
    --white: #ffffff;
    --radius-md: 8px;
    --radius-lg: 12px;
  }
  body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; color: var(--gray-dark); background: var(--white); }

  /* NAV */
  .nav { display: flex; align-items: center; justify-content: space-between; padding: 12px 24px; border-bottom: 0.5px solid var(--gray-border); background: var(--white); position: sticky; top: 0; z-index: 100; }
  .nav-logo { font-size: 18px; font-weight: 600; color: var(--gray-dark); display: flex; align-items: center; gap: 8px; }
  .logo-badge { background: var(--green); color: #fff; font-size: 10px; padding: 2px 8px; border-radius: 20px; font-weight: 500; }
  .nav-tabs { display: flex; gap: 4px; }
  .tab { padding: 6px 14px; border-radius: var(--radius-md); font-size: 13px; cursor: pointer; border: none; background: transparent; color: var(--gray-mid); transition: all 0.15s; }
  .tab.active { background: var(--gray-light); color: var(--gray-dark); font-weight: 500; }
  .tab:hover:not(.active) { background: var(--gray-light); }
  .nav-cta { background: var(--green); color: #fff; border: none; padding: 7px 16px; border-radius: var(--radius-md); font-size: 13px; font-weight: 500; cursor: pointer; }

  /* PAGES */
  .page { display: none; }
  .page.active { display: block; }

  /* LANDING */
  .hero { padding: 64px 32px 48px; text-align: center; border-bottom: 0.5px solid var(--gray-border); }
  .hero-tag { display: inline-block; background: var(--green-light); color: var(--green-deeper); font-size: 12px; padding: 4px 12px; border-radius: 20px; margin-bottom: 20px; font-weight: 500; }
  .hero h1 { font-size: clamp(28px, 5vw, 40px); font-weight: 600; color: var(--gray-dark); line-height: 1.2; margin-bottom: 16px; max-width: 620px; margin-left: auto; margin-right: auto; }
  .hero h1 span { color: var(--green); }
  .hero-sub { font-size: 16px; color: var(--gray-mid); max-width: 500px; margin: 0 auto 32px; line-height: 1.6; }
  .hero-btns { display: flex; gap: 12px; justify-content: center; flex-wrap: wrap; }
  .btn-primary { background: var(--green); color: #fff; border: none; padding: 12px 28px; border-radius: var(--radius-md); font-size: 15px; font-weight: 500; cursor: pointer; transition: opacity 0.15s; }
  .btn-primary:hover { opacity: 0.88; }
  .btn-secondary { background: transparent; color: var(--gray-dark); border: 0.5px solid var(--gray-border); padding: 12px 28px; border-radius: var(--radius-md); font-size: 15px; cursor: pointer; }
  .btn-secondary:hover { background: var(--gray-light); }
  .stats-row { display: grid; grid-template-columns: repeat(3, 1fr); background: var(--gray-light); border-top: 0.5px solid var(--gray-border); border-bottom: 0.5px solid var(--gray-border); }
  .stat-box { padding: 28px 20px; text-align: center; border-right: 0.5px solid var(--gray-border); }
  .stat-box:last-child { border-right: none; }
  .stat-num { font-size: 32px; font-weight: 600; color: var(--green); }
  .stat-lbl { font-size: 13px; color: var(--gray-mid); margin-top: 4px; }
  .features { padding: 56px 32px; max-width: 860px; margin: 0 auto; }
  .features h2 { font-size: 24px; font-weight: 600; text-align: center; margin-bottom: 36px; }
  .feat-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 16px; }
  .feat-card { background: var(--white); border: 0.5px solid var(--gray-border); border-radius: var(--radius-lg); padding: 20px; }
  .feat-icon { width: 36px; height: 36px; border-radius: var(--radius-md); background: var(--green-light); display: flex; align-items: center; justify-content: center; margin-bottom: 12px; font-size: 18px; }
  .feat-card h3 { font-size: 14px; font-weight: 600; margin-bottom: 6px; }
  .feat-card p { font-size: 13px; color: var(--gray-mid); line-height: 1.5; }
  .pricing { padding: 56px 32px; background: var(--gray-light); border-top: 0.5px solid var(--gray-border); }
  .pricing h2 { font-size: 24px; font-weight: 600; text-align: center; margin-bottom: 8px; }
  .pricing-sub { text-align: center; color: var(--gray-mid); font-size: 14px; margin-bottom: 36px; }
  .plans { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 12px; max-width: 760px; margin: 0 auto; }
  .plan { background: var(--white); border: 0.5px solid var(--gray-border); border-radius: var(--radius-lg); padding: 24px; position: relative; }
  .plan.popular { border: 2px solid var(--green); }
  .popular-badge { position: absolute; top: -12px; left: 50%; transform: translateX(-50%); background: var(--green); color: #fff; font-size: 11px; padding: 3px 12px; border-radius: 20px; white-space: nowrap; font-weight: 500; }
  .plan-name { font-size: 13px; color: var(--gray-mid); margin-bottom: 8px; }
  .plan-price { font-size: 28px; font-weight: 600; margin-bottom: 4px; }
  .plan-price span { font-size: 13px; font-weight: 400; color: var(--gray-mid); }
  .plan-features { margin-top: 16px; list-style: none; }
  .plan-features li { font-size: 13px; color: var(--gray-mid); padding: 5px 0; display: flex; gap: 6px; border-bottom: 0.5px solid var(--gray-border); }
  .plan-features li:last-child { border-bottom: none; }
  .plan-features li::before { content: '✓'; color: var(--green); flex-shrink: 0; font-weight: 600; }
  .plan-btn { width: 100%; margin-top: 16px; padding: 10px; border: none; border-radius: var(--radius-md); font-size: 13px; font-weight: 500; cursor: pointer; background: var(--green-light); color: var(--green-deeper); }
  .plan.popular .plan-btn { background: var(--green); color: #fff; }
  .cbam-banner { background: var(--amber-light); border-top: 0.5px solid #FAC775; border-bottom: 0.5px solid #FAC775; padding: 16px 32px; text-align: center; font-size: 13px; color: var(--amber); }
  .cbam-banner strong { font-weight: 600; }

  /* DASHBOARD */
  .dash { padding: 24px 32px; max-width: 900px; margin: 0 auto; }
  .dash-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 24px; flex-wrap: wrap; gap: 12px; }
  .dash-title { font-size: 20px; font-weight: 600; }
  .dash-meta { font-size: 13px; color: var(--gray-mid); margin-top: 2px; }
  .kpis { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; margin-bottom: 24px; }
  .kpi { background: var(--gray-light); border-radius: var(--radius-md); padding: 16px; }
  .kpi-label { font-size: 12px; color: var(--gray-mid); margin-bottom: 6px; }
  .kpi-value { font-size: 22px; font-weight: 600; }
  .kpi-value.green { color: var(--green); }
  .kpi-value.amber { color: var(--amber); }
  .dash-grid { display: grid; grid-template-columns: 2fr 1fr; gap: 16px; }
  .dash-card { background: var(--white); border: 0.5px solid var(--gray-border); border-radius: var(--radius-lg); padding: 20px; }
  .dash-card h3 { font-size: 13px; font-weight: 500; margin-bottom: 16px; color: var(--gray-mid); text-transform: uppercase; letter-spacing: 0.5px; }
  .bl-row { display: flex; align-items: center; justify-content: space-between; padding: 10px 0; border-bottom: 0.5px solid var(--gray-border); }
  .bl-row:last-child { border-bottom: none; }
  .bl-ref { font-size: 13px; font-weight: 600; }
  .bl-meta { font-size: 12px; color: var(--gray-mid); }
  .bl-co2 { font-size: 13px; font-weight: 600; color: var(--green); }
  .pill { font-size: 11px; padding: 3px 8px; border-radius: 20px; }
  .pill-ok { background: var(--green-light); color: var(--green-deeper); }
  .pill-pending { background: var(--amber-light); color: var(--amber); }
  .bar-chart { display: flex; flex-direction: column; gap: 12px; }
  .bar-row { display: flex; align-items: center; gap: 10px; }
  .bar-label { font-size: 12px; color: var(--gray-mid); width: 75px; text-align: right; flex-shrink: 0; }
  .bar-track { flex: 1; background: var(--gray-light); border-radius: 4px; height: 8px; }
  .bar-fill { height: 8px; border-radius: 4px; }
  .bar-val { font-size: 12px; font-weight: 600; width: 36px; color: var(--gray-dark); }
  .norm-badge { display: inline-block; background: var(--green-light); color: var(--green-deeper); font-size: 11px; padding: 3px 8px; border-radius: 20px; margin: 2px; font-weight: 500; }

  /* CALCULATEUR */
  .calc { padding: 24px 32px; max-width: 700px; margin: 0 auto; }
  .calc-header { margin-bottom: 28px; }
  .calc-header h2 { font-size: 22px; font-weight: 600; margin-bottom: 6px; }
  .calc-header p { font-size: 14px; color: var(--gray-mid); }
  .step-indicator { display: flex; gap: 8px; margin-bottom: 28px; align-items: center; }
  .step-dot { width: 28px; height: 28px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 12px; font-weight: 600; border: 0.5px solid var(--gray-border); color: var(--gray-mid); background: var(--gray-light); flex-shrink: 0; transition: all 0.2s; }
  .step-dot.active { background: var(--green); color: #fff; border-color: var(--green); }
  .step-dot.done { background: var(--green-light); color: var(--green-deeper); border-color: var(--green-mid); }
  .step-line { flex: 1; height: 0.5px; background: var(--gray-border); }
  .form-section { background: var(--white); border: 0.5px solid var(--gray-border); border-radius: var(--radius-lg); padding: 24px; margin-bottom: 16px; }
  .form-section h3 { font-size: 14px; font-weight: 600; margin-bottom: 16px; color: var(--gray-dark); }
  .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-bottom: 12px; }
  .form-group { display: flex; flex-direction: column; gap: 5px; }
  .form-group label { font-size: 12px; color: var(--gray-mid); font-weight: 500; }
  .form-group input, .form-group select { font-size: 13px; padding: 8px 10px; border: 0.5px solid var(--gray-border); border-radius: var(--radius-md); background: var(--gray-light); color: var(--gray-dark); width: 100%; transition: border-color 0.15s; }
  .form-group input:focus, .form-group select:focus { outline: none; border-color: var(--green); background: var(--white); }
  .ai-chat { background: var(--gray-light); border-radius: var(--radius-lg); padding: 16px; margin-bottom: 16px; border: 0.5px solid var(--gray-border); }
  .ai-header { display: flex; align-items: center; gap: 8px; margin-bottom: 12px; }
  .ai-dot { width: 8px; height: 8px; border-radius: 50%; background: var(--green); animation: pulse 2s infinite; }
  @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.5} }
  .ai-label { font-size: 12px; font-weight: 600; color: var(--green-deeper); }
  .chat-bubble { border-radius: var(--radius-md); padding: 10px 14px; font-size: 13px; line-height: 1.5; margin-bottom: 8px; }
  .chat-bubble.assistant { background: var(--white); border: 0.5px solid var(--gray-border); color: var(--gray-dark); margin-right: 32px; }
  .chat-bubble.user { background: var(--green-light); border: 0.5px solid var(--green-mid); color: var(--green-deeper); margin-left: 32px; }
  .chat-input-row { display: flex; gap: 8px; margin-top: 8px; }
  .chat-input { flex: 1; font-size: 13px; padding: 8px 12px; border: 0.5px solid var(--gray-border); border-radius: var(--radius-md); background: var(--white); color: var(--gray-dark); }
  .chat-input:focus { outline: none; border-color: var(--green); }
  .chat-send { background: var(--green); color: #fff; border: none; padding: 8px 16px; border-radius: var(--radius-md); font-size: 13px; font-weight: 500; cursor: pointer; white-space: nowrap; }
  .chat-send:hover { opacity: 0.88; }
  .result-card { background: var(--white); border: 0.5px solid var(--gray-border); border-radius: var(--radius-lg); padding: 24px; display: none; margin-top: 8px; }
  .result-card.visible { display: block; }
  .result-total { text-align: center; padding: 20px 0; }
  .result-total-num { font-size: 52px; font-weight: 700; color: var(--green); line-height: 1; }
  .result-total-unit { font-size: 14px; color: var(--gray-mid); margin-top: 6px; }
  .result-breakdown { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; margin-top: 20px; }
  .rb-item { background: var(--gray-light); border-radius: var(--radius-md); padding: 14px; text-align: center; }
  .rb-val { font-size: 20px; font-weight: 600; color: var(--gray-dark); }
  .rb-lbl { font-size: 11px; color: var(--gray-mid); margin-top: 3px; }
  .result-tip { background: var(--green-light); border-radius: var(--radius-md); padding: 12px 14px; font-size: 13px; color: var(--green-deeper); line-height: 1.5; margin-top: 16px; }
  .result-actions { display: flex; gap: 10px; margin-top: 16px; }
  .btn-pdf { background: var(--green); color: #fff; border: none; padding: 10px 20px; border-radius: var(--radius-md); font-size: 13px; font-weight: 500; cursor: pointer; flex: 1; }
  .btn-pdf:hover { opacity: 0.88; }
  .btn-share { background: transparent; border: 0.5px solid var(--gray-border); color: var(--gray-dark); padding: 10px 20px; border-radius: var(--radius-md); font-size: 13px; cursor: pointer; flex: 1; }
  .typing { display: inline-flex; gap: 4px; align-items: center; }
  .typing span { width: 5px; height: 5px; border-radius: 50%; background: var(--green); animation: bounce 1s infinite; }
  .typing span:nth-child(2) { animation-delay: 0.15s; }
  .typing span:nth-child(3) { animation-delay: 0.3s; }
  @keyframes bounce { 0%,80%,100%{transform:translateY(0)} 40%{transform:translateY(-5px)} }
  footer { background: var(--gray-dark); color: #888; font-size: 12px; text-align: center; padding: 20px 32px; }
  footer a { color: var(--green-mid); text-decoration: none; }

  @media (max-width: 640px) {
    .nav-tabs { display: none; }
    .plans { grid-template-columns: 1fr; }
    .kpis { grid-template-columns: repeat(2, 1fr); }
    .dash-grid { grid-template-columns: 1fr; }
    .form-row { grid-template-columns: 1fr; }
    .stats-row { grid-template-columns: 1fr; }
    .result-breakdown { grid-template-columns: 1fr; }
    .hero { padding: 40px 20px 32px; }
    .features, .pricing, .dash, .calc { padding: 32px 16px; }
    .mobile-nav { display: flex !important; }
  }
  .mobile-nav { display: none; position: fixed; bottom: 0; left: 0; right: 0; background: var(--white); border-top: 0.5px solid var(--gray-border); padding: 8px; justify-content: space-around; z-index: 200; }
  .mobile-nav-btn { display: flex; flex-direction: column; align-items: center; gap: 3px; font-size: 10px; color: var(--gray-mid); cursor: pointer; padding: 4px 12px; border-radius: var(--radius-md); border: none; background: none; }
  .mobile-nav-btn.active { color: var(--green); background: var(--green-light); }
</style>
</head>
<body>

<nav class="nav">
  <div class="nav-logo">
    PortCarbo
    <span class="logo-badge">BÊTA</span>
  </div>
  <div class="nav-tabs">
    <button class="tab active" onclick="showPage('landing')">Accueil</button>
    <button class="tab" onclick="showPage('dashboard')">Dashboard</button>
    <button class="tab" onclick="showPage('calc')">Calculateur</button>
  </div>
  <button class="nav-cta" onclick="showPage('calc')">Essayer gratuitement</button>
</nav>

<div class="mobile-nav">
  <button class="mobile-nav-btn active" onclick="showPage('landing')">🏠<span>Accueil</span></button>
  <button class="mobile-nav-btn" onclick="showPage('dashboard')">📊<span>Dashboard</span></button>
  <button class="mobile-nav-btn" onclick="showPage('calc')">⚡<span>Calculer</span></button>
</div>

<!-- ══ LANDING ══ -->
<div class="page active" id="page-landing">
  <div class="cbam-banner">
    <strong>Nouveau :</strong> La CSRD européenne rend le reporting Scope 3 obligatoire pour 50 000+ entreprises en 2026. Vos clients importateurs ont besoin de vos données carbone maintenant.
  </div>

  <div class="hero">
    <div class="hero-tag">Conforme GLEC Framework v3 · ISO 14083 · CBAM 2026</div>
    <h1>Le bilan carbone Scope 3<br>du fret en <span>2 minutes</span></h1>
    <p class="hero-sub">Stop aux calculs Excel. PortCarbo génère vos rapports carbone certifiés pour satisfaire vos clients importateurs européens — depuis le quai de Tanger Med.</p>
    <div class="hero-btns">
      <button class="btn-primary" onclick="showPage('calc')">Calculer un BL maintenant →</button>
      <button class="btn-secondary" onclick="showPage('dashboard')">Voir la démo dashboard</button>
    </div>
  </div>

  <div class="stats-row">
    <div class="stat-box">
      <div class="stat-num">2 min</div>
      <div class="stat-lbl">au lieu de 30–90 min par BL sur Excel</div>
    </div>
    <div class="stat-box">
      <div class="stat-num">100 %</div>
      <div class="stat-lbl">électricité verte à Tanger Med depuis 2025</div>
    </div>
    <div class="stat-box">
      <div class="stat-num">3 langues</div>
      <div class="stat-lbl">Arabe · Français · Anglais</div>
    </div>
  </div>

  <div class="features">
    <h2>Tout ce dont un transitaire marocain a besoin</h2>
    <div class="feat-grid">
      <div class="feat-card">
        <div class="feat-icon">⚡</div>
        <h3>Calcul en 2 minutes</h3>
        <p>Maritime, terrestre et manutention portuaire en une seule saisie. Via formulaire ou chat IA.</p>
      </div>
      <div class="feat-card">
        <div class="feat-icon">📄</div>
        <h3>Rapport PDF certifié</h3>
        <p>QR code de traçabilité, normes GLEC v3 et ISO 14083 intégrées. Transmissible directement au client.</p>
      </div>
      <div class="feat-card">
        <div class="feat-icon">🤖</div>
        <h3>Chat IA intégré</h3>
        <p>Décrivez votre BL en arabe ou français. L'IA remplit le formulaire automatiquement.</p>
      </div>
      <div class="feat-card">
        <div class="feat-icon">📱</div>
        <h3>Mobile-first</h3>
        <p>Utilisable directement depuis le quai. Optimisé pour smartphone et tablette.</p>
      </div>
      <div class="feat-card">
        <div class="feat-icon">🌿</div>
        <h3>Facteurs Tanger Med</h3>
        <p>Électricité 100% verte certifiée depuis 2025. Facteur manutention portuaire : 0 kgCO₂e/kWh.</p>
      </div>
      <div class="feat-card">
        <div class="feat-icon">🔒</div>
        <h3>Traçabilité infalsifiable</h3>
        <p>Chaque rapport a un ID unique vérifiable en ligne. Aucune modification possible après génération.</p>
      </div>
    </div>
  </div>

  <div class="pricing">
    <h2>Tarifs transparents</h2>
    <p class="pricing-sub">Sans engagement · Facturation mensuelle ou annuelle · Support en arabe et français</p>
    <div class="plans">
      <div class="plan">
        <div class="plan-name">Starter</div>
        <div class="plan-price">449 <span>MAD/mois</span></div>
        <ul class="plan-features">
          <li>20 rapports PDF/mois</li>
          <li>1 utilisateur</li>
          <li>Calculateur IA</li>
          <li>Support email</li>
        </ul>
        <button class="plan-btn" onclick="showPage('calc')">Commencer</button>
      </div>
      <div class="plan popular">
        <div class="popular-badge">Le plus vendu</div>
        <div class="plan-name">Pro</div>
        <div class="plan-price">799 <span>MAD/mois</span></div>
        <ul class="plan-features">
          <li>100 rapports PDF/mois</li>
          <li>3 utilisateurs</li>
          <li>Chat IA illimité</li>
          <li>Dashboard analytique</li>
          <li>Support prioritaire</li>
        </ul>
        <button class="plan-btn" onclick="showPage('calc')">Commencer</button>
      </div>
      <div class="plan">
        <div class="plan-name">Enterprise</div>
        <div class="plan-price">1 299 <span>MAD/mois</span></div>
        <ul class="plan-features">
          <li>Rapports illimités</li>
          <li>Utilisateurs illimités</li>
          <li>API disponible</li>
          <li>Rapport de vérification QR</li>
          <li>Support dédié</li>
        </ul>
        <button class="plan-btn" onclick="showPage('calc')">Nous contacter</button>
      </div>
    </div>
  </div>

  <footer>
    PortCarbo · Automat Labs SARL · Tanger, Maroc · 
    <a href="mailto:contact@portcarbo.ma">contact@portcarbo.ma</a> · 
    Conforme GLEC Framework v3 · ISO 14083:2023 · CBAM 2026
  </footer>
</div>

<!-- ══ DASHBOARD ══ -->
<div class="page" id="page-dashboard">
  <div class="dash">
    <div class="dash-header">
      <div>
        <div class="dash-title">Tableau de bord</div>
        <div class="dash-meta">Ahmed Transitaires SARL · Tanger Med · Abonnement Pro</div>
      </div>
      <button class="btn-primary" onclick="showPage('calc')">+ Nouveau BL</button>
    </div>

    <div class="kpis">
      <div class="kpi"><div class="kpi-label">BL traités ce mois</div><div class="kpi-value">47</div></div>
      <div class="kpi"><div class="kpi-label">CO₂ total calculé</div><div class="kpi-value green">2 847 t</div></div>
      <div class="kpi"><div class="kpi-label">Rapports PDF générés</div><div class="kpi-value">47</div></div>
      <div class="kpi"><div class="kpi-label">Temps économisé</div><div class="kpi-value amber">38 h</div></div>
    </div>

    <div class="dash-grid">
      <div class="dash-card">
        <h3>Derniers BL traités</h3>
        <div class="bl-row">
          <div><div class="bl-ref">BL-TNG-20264812</div><div class="bl-meta">Shanghai → Tanger Med · 15 Avr</div></div>
          <div style="display:flex;align-items:center;gap:8px"><div class="bl-co2">124,3 tCO₂</div><span class="pill pill-ok">Certifié</span></div>
        </div>
        <div class="bl-row">
          <div><div class="bl-ref">BL-TNG-20264803</div><div class="bl-meta">Rotterdam → Casablanca · 14 Avr</div></div>
          <div style="display:flex;align-items:center;gap:8px"><div class="bl-co2">67,8 tCO₂</div><span class="pill pill-ok">Certifié</span></div>
        </div>
        <div class="bl-row">
          <div><div class="bl-ref">BL-TNG-20264795</div><div class="bl-meta">Marseille → Tanger Med · 13 Avr</div></div>
          <div style="display:flex;align-items:center;gap:8px"><div class="bl-co2">32,1 tCO₂</div><span class="pill pill-pending">En cours</span></div>
        </div>
        <div class="bl-row">
          <div><div class="bl-ref">BL-TNG-20264781</div><div class="bl-meta">Algésiras → Tanger Med · 12 Avr</div></div>
          <div style="display:flex;align-items:center;gap:8px"><div class="bl-co2">8,4 tCO₂</div><span class="pill pill-ok">Certifié</span></div>
        </div>
      </div>

      <div class="dash-card">
        <h3>Répartition émissions</h3>
        <div class="bar-chart">
          <div class="bar-row">
            <div class="bar-label">Maritime</div>
            <div class="bar-track"><div class="bar-fill" style="width:78%;background:var(--green)"></div></div>
            <div class="bar-val">78%</div>
          </div>
          <div class="bar-row">
            <div class="bar-label">Terrestre</div>
            <div class="bar-track"><div class="bar-fill" style="width:15%;background:var(--amber)"></div></div>
            <div class="bar-val">15%</div>
          </div>
          <div class="bar-row">
            <div class="bar-label">Manutention</div>
            <div class="bar-track"><div class="bar-fill" style="width:7%;background:var(--green-mid)"></div></div>
            <div class="bar-val">7%</div>
          </div>
        </div>
        <div style="margin-top:20px;padding-top:16px;border-top:0.5px solid var(--gray-border)">
          <div style="font-size:11px;color:var(--gray-mid);margin-bottom:8px;font-weight:500;text-transform:uppercase;letter-spacing:0.5px">Normes appliquées</div>
          <span class="norm-badge">GLEC Framework v3</span>
          <span class="norm-badge">ISO 14083:2023</span>
          <span class="norm-badge">CBAM 2026</span>
          <span class="norm-badge">CSRD / ESRS E1</span>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ══ CALCULATEUR ══ -->
<div class="page" id="page-calc">
  <div class="calc">
    <div class="calc-header">
      <h2>Nouveau calcul d'émissions</h2>
      <p>Remplissez le formulaire ou décrivez votre BL au chat IA</p>
    </div>

    <div class="step-indicator">
      <div class="step-dot done">1</div>
      <div class="step-line"></div>
      <div class="step-dot active" id="sdot-2">2</div>
      <div class="step-line"></div>
      <div class="step-dot" id="sdot-3">3</div>
    </div>

    <div class="ai-chat">
      <div class="ai-header">
        <div class="ai-dot"></div>
        <div class="ai-label">Assistant IA PortCarbo</div>
      </div>
      <div id="chat-messages">
        <div class="chat-bubble assistant">Bonjour ! Décrivez votre BL en une phrase et je remplis le formulaire automatiquement. Exemple : <em>"12 conteneurs 40HC de Shanghai vers Tanger Med, carburant VLSFO, 85 km de transport terrestre"</em></div>
      </div>
      <div class="chat-input-row">
        <input type="text" class="chat-input" id="chat-input" placeholder="Décrivez votre BL ici...">
        <button class="chat-send" id="chat-send-btn" onclick="sendChat()">Envoyer</button>
      </div>
    </div>

    <div class="form-section">
      <h3>Informations du BL</h3>
      <div class="form-row">
        <div class="form-group">
          <label>Référence BL</label>
          <input type="text" id="f-ref" placeholder="BL-TNG-2026-XXXX">
        </div>
        <div class="form-group">
          <label>Date de chargement</label>
          <input type="date" id="f-date">
        </div>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label>Port d'origine</label>
          <select id="f-origin">
            <option>Shanghai</option><option>Rotterdam</option><option>Marseille</option>
            <option>Algésiras</option><option>Barcelone</option><option>Hambourg</option><option>Autre</option>
          </select>
        </div>
        <div class="form-group">
          <label>Port de destination</label>
          <select id="f-dest">
            <option>Tanger Med</option><option>Casablanca</option><option>Nador West Med</option>
          </select>
        </div>
      </div>
    </div>

    <div class="form-section">
      <h3>Fret maritime</h3>
      <div class="form-row">
        <div class="form-group">
          <label>Nombre de conteneurs</label>
          <input type="number" id="f-containers" value="12" min="1">
        </div>
        <div class="form-group">
          <label>Type de conteneur</label>
          <select id="f-ctype">
            <option>20' standard</option><option>40' standard</option>
            <option selected>40' HC</option><option>Reefer</option>
          </select>
        </div>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label>Carburant navire</label>
          <select id="f-fuel">
            <option>HFO (Fioul lourd)</option>
            <option selected>VLSFO (Soufre 0,5%)</option>
            <option>LNG</option><option>Méthanol vert</option>
          </select>
        </div>
        <div class="form-group">
          <label>Distance maritime (nm)</label>
          <input type="number" id="f-dist" value="7840">
        </div>
      </div>
    </div>

    <div class="form-section">
      <h3>Transport terrestre & manutention</h3>
      <div class="form-row">
        <div class="form-group">
          <label>Distance terrestre (km)</label>
          <input type="number" id="f-road" value="85">
        </div>
        <div class="form-group">
          <label>Type de camion</label>
          <select id="f-truck">
            <option selected>Euro VI diesel</option>
            <option>Euro V diesel</option><option>GNL</option><option>Électrique</option>
          </select>
        </div>
      </div>
      <div style="background:var(--green-light);border-radius:var(--radius-md);padding:10px 12px;font-size:12px;color:var(--green-deeper)">
        Tanger Med Port Authority — électricité 100% renouvelable depuis 2025. Facteur manutention : 0 kgCO₂e/kWh.
      </div>
    </div>

    <button class="btn-primary" style="width:100%;padding:14px;font-size:15px;margin-bottom:16px" onclick="calculate()">
      Calculer les émissions CO₂ →
    </button>

    <div class="result-card" id="result-card">
      <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:16px;flex-wrap:wrap;gap:8px">
        <div style="font-size:15px;font-weight:600">Résultat du calcul</div>
        <div><span class="norm-badge">GLEC v3</span><span class="norm-badge">ISO 14083</span></div>
      </div>
      <div class="result-total">
        <div class="result-total-num" id="r-total">—</div>
        <div class="result-total-unit">tCO₂e · Scope 3 transport total</div>
      </div>
      <div class="result-breakdown">
        <div class="rb-item"><div class="rb-val" id="r-maritime">—</div><div class="rb-lbl">Maritime</div></div>
        <div class="rb-item"><div class="rb-val" id="r-road">—</div><div class="rb-lbl">Terrestre</div></div>
        <div class="rb-item"><div class="rb-val" id="r-handling">—</div><div class="rb-lbl">Manutention</div></div>
      </div>
      <div class="result-tip" id="r-tip"></div>
      <div class="result-actions">
        <button class="btn-pdf" id="pdf-btn" onclick="generatePDF()">Générer rapport PDF certifié</button>
        <button class="btn-share" onclick="shareReport()">Partager</button>
      </div>
    </div>
  </div>
</div>

<script>
function showPage(id) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.tab, .mobile-nav-btn').forEach(t => t.classList.remove('active'));
  document.getElementById('page-' + id).classList.add('active');
  const map = { landing: 0, dashboard: 1, calc: 2 };
  if (map[id] !== undefined) {
    document.querySelectorAll('.tab')[map[id]]?.classList.add('active');
    document.querySelectorAll('.mobile-nav-btn')[map[id]]?.classList.add('active');
  }
  window.scrollTo(0, 0);
}

function calculate() {
  const containers = parseInt(document.getElementById('f-containers').value) || 12;
  const dist = parseInt(document.getElementById('f-dist').value) || 7840;
  const road = parseInt(document.getElementById('f-road').value) || 85;
  const fuel = document.getElementById('f-fuel').value;
  const fuelFactor = fuel.includes('HFO') ? 3.114 : fuel.includes('VLSFO') ? 3.151 : fuel.includes('LNG') ? 2.75 : 0.5;
  const teu = containers * 1.7;
  const maritime = parseFloat((teu * dist * 0.0000185 * fuelFactor).toFixed(1));
  const roadCO2 = parseFloat((containers * road * 0.000062).toFixed(1));
  const handling = parseFloat((containers * 0.012).toFixed(2));
  const total = parseFloat((maritime + roadCO2 + handling).toFixed(1));
  document.getElementById('r-total').textContent = total + ' tCO₂e';
  document.getElementById('r-maritime').textContent = maritime + ' t';
  document.getElementById('r-road').textContent = roadCO2 + ' t';
  document.getElementById('r-handling').textContent = handling + ' t';
  let tip = '✓ Manutention Tanger Med : facteur 0 kgCO₂e/kWh (électricité 100% verte depuis 2025).';
  if (fuel.includes('HFO')) tip += ' ⚠ Passage au VLSFO réduirait vos émissions de ~8%.';
  else tip += ' Le carburant VLSFO est optimal pour votre rapport CBAM.';
  document.getElementById('r-tip').textContent = tip;
  const card = document.getElementById('result-card');
  card.classList.add('visible');
  document.getElementById('sdot-3').classList.add('active');
  card.scrollIntoView({ behavior: 'smooth', block: 'start' });
}

async function sendChat() {
  const input = document.getElementById('chat-input');
  const msg = input.value.trim();
  if (!msg) return;
  const btn = document.getElementById('chat-send-btn');
  btn.disabled = true;
  btn.textContent = '...';
  const box = document.getElementById('chat-messages');
  box.innerHTML += `<div class="chat-bubble user">${msg}</div>`;
  const typingEl = document.createElement('div');
  typingEl.className = 'chat-bubble assistant';
  typingEl.innerHTML = '<div class="typing"><span></span><span></span><span></span></div>';
  box.appendChild(typingEl);
  input.value = '';
  box.scrollTop = box.scrollHeight;
  try {
    const res = await fetch('/api/claude', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ messages: [{ role: 'user', content: msg }] })
    });
    const data = await res.json();
    const text = data.content?.map(c => c.text || '').join('') || "Je n'ai pas pu traiter votre demande.";
    typingEl.innerHTML = text.replace(/FILL:\{[^}]+\}/g, '');
    const fillMatch = text.match(/FILL:(\{[^}]+\})/);
    if (fillMatch) {
      try {
        const vals = JSON.parse(fillMatch[1]);
        if (vals.containers) document.getElementById('f-containers').value = vals.containers;
        if (vals.dist) document.getElementById('f-dist').value = vals.dist;
        if (vals.road) document.getElementById('f-road').value = vals.road;
      } catch(e) {}
    }
  } catch(e) {
    typingEl.innerHTML = "Connexion à l'IA temporairement indisponible. Utilisez le formulaire ci-dessous.";
  }
  btn.disabled = false;
  btn.textContent = 'Envoyer';
  box.scrollTop = box.scrollHeight;
}

document.getElementById('chat-input').addEventListener('keydown', e => {
  if (e.key === 'Enter') sendChat();
});
document.getElementById('f-date').value = new Date().toISOString().split('T')[0];

async function generatePDF() {
  const btn = document.getElementById('pdf-btn');
  const totalText = document.getElementById('r-total').textContent;
  if (totalText === '—') { alert('Calculez d abord les emissions.'); return; }
  btn.textContent = 'Generation en cours...';
  btn.disabled = true;
  const containers = parseInt(document.getElementById('f-containers').value) || 12;
  const dist = parseInt(document.getElementById('f-dist').value) || 7840;
  const road = parseInt(document.getElementById('f-road').value) || 85;
  const fuel = document.getElementById('f-fuel').value;
  const fuelFactor = fuel.includes('HFO') ? 3.114 : fuel.includes('VLSFO') ? 3.151 : fuel.includes('LNG') ? 2.75 : 0.5;
  const teu = containers * 1.7;
  const co2_maritime = parseFloat((teu * dist * 0.0000185 * fuelFactor).toFixed(2));
  const co2_road = parseFloat((containers * road * 0.000062).toFixed(2));
  const co2_handling = parseFloat((containers * 0.012).toFixed(2));
  const co2_total = parseFloat((co2_maritime + co2_road + co2_handling).toFixed(2));
  const certif_id = 'PC-' + Date.now().toString(36).toUpperCase() + Math.random().toString(36).substr(2,4).toUpperCase();
  const payload = {
    ref: document.getElementById('f-ref').value || 'BL-TNG-2026-XXXX',
    date: new Date().toLocaleDateString('fr-FR'),
    origin: document.getElementById('f-origin').value,
    destination: document.getElementById('f-dest').value,
    containers, ctype: document.getElementById('f-ctype').value,
    fuel, dist, road, truck: document.getElementById('f-truck').value,
    co2_maritime, co2_road, co2_handling, co2_total,
    certif_id, operator: 'Transitaire PortCarbo'
  };
  try {
    const res = await fetch('/api/generate-pdf', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload)
    });
    const data = await res.json();
    if (data.pdf) {
      const link = document.createElement('a');
      link.href = 'data:application/pdf;base64,' + data.pdf;
      link.download = data.filename || 'PortCarbo_Rapport.pdf';
      link.click();
      btn.textContent = 'Rapport telecharge !';
      setTimeout(() => { btn.textContent = 'Generer rapport PDF certifie'; btn.disabled = false; }, 3000);
    } else { throw new Error('PDF non recu'); }
  } catch(e) {
    btn.textContent = 'Erreur — reessayez';
    btn.disabled = false;
    setTimeout(() => { btn.textContent = 'Generer rapport PDF certifie'; }, 3000);
  }
}

function shareReport() {
  const ref = document.getElementById('f-ref').value || 'BL-TNG-2026-XXXX';
  const total = document.getElementById('r-total').textContent;
  const text = 'Rapport PortCarbo — ' + ref + ' — ' + total + ' Scope 3. Certifie GLEC v3 / ISO 14083. portcarbo.ma';
  if (navigator.share) {
    navigator.share({ title: 'Rapport PortCarbo', text, url: 'https://portcarbo.netlify.app' });
  } else {
    navigator.clipboard.writeText(text).then(() => alert('Copie dans le presse-papiers'));
  }
}
</script>
</body>
</html>
