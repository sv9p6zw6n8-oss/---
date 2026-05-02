<>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>نِداد للتصاميم — عرض سعر احترافي</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;900&family=Tajawal:wght@300;400;500;700;800&display=swap" rel="stylesheet">
<style>
  :root {
    --gold: #C9A84C;
    --gold-light: #E8C96A;
    --gold-glow: rgba(201,168,76,0.25);
    --dark: #0A0A0C;
    --dark2: #111116;
    --dark3: #18181F;
    --dark4: #1E1E28;
    --text: #F0EDE6;
    --text-muted: #8A8499;
    --accent: #7B6FE8;
    --accent-glow: rgba(123,111,232,0.2);
    --green: #4ADE80;
    --red: #F87171;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--dark);
    color: var(--text);
    font-family: 'Cairo', sans-serif;
    overflow-x: hidden;
    cursor: default;
  }

  /* GRAIN OVERLAY */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 512 512' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.75' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 9999;
    opacity: 0.4;
  }

  /* ====== HERO ====== */
  .hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    position: relative;
    padding: 60px 24px;
    text-align: center;
    overflow: hidden;
  }

  .hero-bg {
    position: absolute;
    inset: 0;
    background:
      radial-gradient(ellipse 80% 60% at 50% 0%, rgba(201,168,76,0.12) 0%, transparent 65%),
      radial-gradient(ellipse 60% 40% at 20% 80%, rgba(123,111,232,0.1) 0%, transparent 60%),
      radial-gradient(ellipse 40% 50% at 80% 60%, rgba(201,168,76,0.06) 0%, transparent 50%);
  }

  .hero-grid {
    position: absolute;
    inset: 0;
    background-image:
      linear-gradient(rgba(201,168,76,0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(201,168,76,0.04) 1px, transparent 1px);
    background-size: 60px 60px;
    mask-image: radial-gradient(ellipse 70% 70% at 50% 50%, black 0%, transparent 100%);
  }

  .badge {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: rgba(201,168,76,0.08);
    border: 1px solid rgba(201,168,76,0.25);
    padding: 8px 20px;
    border-radius: 100px;
    font-size: 13px;
    font-weight: 600;
    color: var(--gold);
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 28px;
    animation: fadeUp 0.8s ease both;
  }

  .badge::before {
    content: '';
    width: 6px; height: 6px;
    border-radius: 50%;
    background: var(--gold);
    box-shadow: 0 0 8px var(--gold);
    animation: pulse 2s ease-in-out infinite;
  }

  @keyframes pulse {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.5; transform: scale(0.8); }
  }

  .hero-title {
    font-family: 'Tajawal', sans-serif;
    font-size: clamp(36px, 7vw, 80px);
    font-weight: 800;
    line-height: 1.1;
    margin-bottom: 16px;
    animation: fadeUp 0.8s 0.1s ease both;
  }

  .hero-title span {
    background: linear-gradient(135deg, var(--gold-light) 0%, var(--gold) 50%, #A87C2A 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .hero-sub {
    font-size: clamp(14px, 2.5vw, 18px);
    color: var(--text-muted);
    max-width: 520px;
    line-height: 1.8;
    margin-bottom: 48px;
    animation: fadeUp 0.8s 0.2s ease both;
  }

  .client-card {
    background: linear-gradient(135deg, var(--dark3), var(--dark4));
    border: 1px solid rgba(201,168,76,0.15);
    border-radius: 20px;
    padding: 20px 36px;
    display: inline-flex;
    align-items: center;
    gap: 16px;
    margin-bottom: 60px;
    animation: fadeUp 0.8s 0.3s ease both;
    box-shadow: 0 20px 60px rgba(0,0,0,0.4), inset 0 1px 0 rgba(255,255,255,0.05);
  }

  .client-avatar {
    width: 48px; height: 48px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--accent), var(--gold));
    display: flex; align-items: center; justify-content: center;
    font-size: 20px;
    font-weight: 700;
  }

  .client-info { text-align: right; }
  .client-name { font-weight: 700; font-size: 16px; }
  .client-label { font-size: 12px; color: var(--text-muted); }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(24px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* ====== SECTION ====== */
  section {
    padding: 80px 24px;
    max-width: 1100px;
    margin: 0 auto;
  }

  .section-label {
    display: flex;
    align-items: center;
    gap: 12px;
    font-size: 12px;
    font-weight: 700;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 16px;
  }

  .section-label::after {
    content: '';
    flex: 1;
    height: 1px;
    background: linear-gradient(90deg, rgba(201,168,76,0.4), transparent);
  }

  .section-title {
    font-family: 'Tajawal', sans-serif;
    font-size: clamp(26px, 4vw, 42px);
    font-weight: 800;
    margin-bottom: 12px;
    line-height: 1.2;
  }

  .section-desc {
    color: var(--text-muted);
    font-size: 16px;
    line-height: 1.8;
    max-width: 560px;
    margin-bottom: 48px;
  }

  /* ====== SERVICES GRID ====== */
  .services-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 20px;
  }

  .service-card {
    background: var(--dark3);
    border: 1px solid rgba(255,255,255,0.06);
    border-radius: 20px;
    padding: 28px;
    position: relative;
    overflow: hidden;
    transition: transform 0.3s ease, border-color 0.3s ease, box-shadow 0.3s ease;
    cursor: default;
  }

  .service-card::before {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(ellipse 60% 60% at 50% 0%, var(--gold-glow), transparent);
    opacity: 0;
    transition: opacity 0.3s ease;
  }

  .service-card:hover {
    transform: translateY(-4px);
    border-color: rgba(201,168,76,0.3);
    box-shadow: 0 20px 60px rgba(0,0,0,0.3), 0 0 0 1px rgba(201,168,76,0.1);
  }

  .service-card:hover::before { opacity: 1; }

  .service-icon {
    width: 52px; height: 52px;
    border-radius: 14px;
    display: flex; align-items: center; justify-content: center;
    font-size: 24px;
    margin-bottom: 20px;
    position: relative;
  }

  .icon-gold { background: rgba(201,168,76,0.15); }
  .icon-purple { background: rgba(123,111,232,0.15); }
  .icon-blue { background: rgba(59,130,246,0.15); }
  .icon-green { background: rgba(74,222,128,0.15); }
  .icon-orange { background: rgba(251,146,60,0.15); }

  .service-name {
    font-family: 'Tajawal', sans-serif;
    font-size: 18px;
    font-weight: 700;
    margin-bottom: 8px;
  }

  .service-desc {
    font-size: 13px;
    color: var(--text-muted);
    line-height: 1.7;
    margin-bottom: 16px;
  }

  .service-includes {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  .include-item {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 12px;
    color: #A09AB8;
  }

  .include-item::before {
    content: '✓';
    color: var(--gold);
    font-weight: 700;
    font-size: 11px;
  }

  /* ====== PRICING BOX ====== */
  .pricing-wrapper {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 24px;
    align-items: start;
  }

  @media (max-width: 700px) {
    .pricing-wrapper { grid-template-columns: 1fr; }
  }

  .price-main {
    background: linear-gradient(160deg, var(--dark3), var(--dark4));
    border: 1px solid rgba(201,168,76,0.3);
    border-radius: 24px;
    padding: 40px;
    position: relative;
    overflow: hidden;
    box-shadow: 0 0 80px rgba(201,168,76,0.08), 0 30px 60px rgba(0,0,0,0.4);
  }

  .price-main::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 2px;
    background: linear-gradient(90deg, transparent, var(--gold), transparent);
  }

  .price-main::after {
    content: '';
    position: absolute;
    top: -40px; right: -40px;
    width: 200px; height: 200px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(201,168,76,0.12), transparent);
  }

  .price-tag {
    font-size: 13px;
    color: var(--text-muted);
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 12px;
    font-weight: 600;
  }

  .price-amount {
    font-family: 'Tajawal', sans-serif;
    font-size: 72px;
    font-weight: 900;
    line-height: 1;
    background: linear-gradient(135deg, var(--gold-light), var(--gold));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin-bottom: 4px;
  }

  .price-currency {
    font-size: 24px;
    vertical-align: super;
    font-weight: 700;
  }

  .price-note {
    font-size: 13px;
    color: var(--text-muted);
    margin-bottom: 32px;
    line-height: 1.6;
  }

  .payment-steps {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  .payment-step {
    display: flex;
    align-items: center;
    gap: 16px;
    padding: 14px 18px;
    border-radius: 14px;
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.06);
  }

  .step-num {
    width: 32px; height: 32px;
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 13px;
    font-weight: 700;
    flex-shrink: 0;
  }

  .step-1 { background: rgba(201,168,76,0.2); color: var(--gold); }
  .step-2 { background: rgba(74,222,128,0.2); color: var(--green); }

  .step-text { font-size: 13px; color: var(--text-muted); }
  .step-text strong { color: var(--text); font-weight: 700; }

  .price-benefits {
    background: var(--dark3);
    border: 1px solid rgba(255,255,255,0.06);
    border-radius: 24px;
    padding: 32px;
  }

  .benefit-title {
    font-weight: 700;
    margin-bottom: 20px;
    font-size: 16px;
    color: var(--text-muted);
    letter-spacing: 1px;
    text-transform: uppercase;
    font-size: 12px;
  }

  .benefit-list {
    display: flex;
    flex-direction: column;
    gap: 14px;
  }

  .benefit-item {
    display: flex;
    align-items: flex-start;
    gap: 12px;
    font-size: 14px;
    line-height: 1.5;
  }

  .benefit-dot {
    width: 20px; height: 20px;
    border-radius: 50%;
    background: rgba(201,168,76,0.15);
    border: 1px solid rgba(201,168,76,0.3);
    display: flex; align-items: center; justify-content: center;
    font-size: 10px;
    color: var(--gold);
    flex-shrink: 0;
    margin-top: 2px;
  }

  /* ====== TIMELINE ====== */
  .timeline {
    position: relative;
    padding-right: 32px;
  }

  .timeline::before {
    content: '';
    position: absolute;
    right: 10px; top: 0; bottom: 0;
    width: 1px;
    background: linear-gradient(180deg, var(--gold), rgba(201,168,76,0.1));
  }

  .timeline-item {
    position: relative;
    margin-bottom: 32px;
    padding-right: 28px;
  }

  .timeline-dot {
    position: absolute;
    right: -7px;
    top: 6px;
    width: 16px; height: 16px;
    border-radius: 50%;
    background: var(--dark);
    border: 2px solid var(--gold);
    box-shadow: 0 0 12px var(--gold-glow);
  }

  .timeline-day {
    font-size: 11px;
    color: var(--gold);
    font-weight: 700;
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 4px;
  }

  .timeline-title {
    font-weight: 700;
    font-size: 16px;
    margin-bottom: 4px;
  }

  .timeline-desc {
    font-size: 13px;
    color: var(--text-muted);
    line-height: 1.6;
  }

  /* ====== CTA ====== */
  .cta-section {
    text-align: center;
    padding: 80px 24px 100px;
    position: relative;
  }

  .cta-section::before {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(ellipse 70% 60% at 50% 50%, rgba(201,168,76,0.06), transparent);
  }

  .cta-title {
    font-family: 'Tajawal', sans-serif;
    font-size: clamp(28px, 5vw, 52px);
    font-weight: 800;
    margin-bottom: 16px;
    position: relative;
  }

  .cta-desc {
    color: var(--text-muted);
    font-size: 16px;
    line-height: 1.8;
    margin-bottom: 40px;
    max-width: 480px;
    margin-right: auto;
    margin-left: auto;
    position: relative;
  }

  .btn-primary {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    background: linear-gradient(135deg, var(--gold-light), var(--gold), #A07C30);
    color: #0A0A0C;
    padding: 16px 40px;
    border-radius: 100px;
    font-family: 'Cairo', sans-serif;
    font-size: 16px;
    font-weight: 700;
    text-decoration: none;
    position: relative;
    transition: transform 0.2s ease, box-shadow 0.3s ease;
    box-shadow: 0 8px 32px rgba(201,168,76,0.35);
  }

  .btn-primary:hover {
    transform: translateY(-2px) scale(1.02);
    box-shadow: 0 16px 48px rgba(201,168,76,0.5);
  }

  .btn-secondary {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    background: transparent;
    color: var(--text-muted);
    padding: 16px 32px;
    border-radius: 100px;
    font-size: 15px;
    font-weight: 600;
    text-decoration: none;
    border: 1px solid rgba(255,255,255,0.1);
    transition: all 0.2s ease;
    margin-right: 12px;
  }

  .btn-secondary:hover {
    color: var(--text);
    border-color: rgba(255,255,255,0.25);
    background: rgba(255,255,255,0.04);
  }

  /* ====== DIVIDER ====== */
  .divider {
    height: 1px;
    background: linear-gradient(90deg, transparent, rgba(201,168,76,0.15), transparent);
    max-width: 1100px;
    margin: 0 auto;
  }

  /* ====== FOOTER ====== */
  footer {
    padding: 32px 24px;
    text-align: center;
    color: var(--text-muted);
    font-size: 13px;
    border-top: 1px solid rgba(255,255,255,0.05);
  }

  footer span { color: var(--gold); }

  /* ====== TRUST BADGES ====== */
  .trust-row {
    display: flex;
    flex-wrap: wrap;
    gap: 16px;
    justify-content: center;
    margin-top: 40px;
  }

  .trust-badge {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 10px 20px;
    border-radius: 100px;
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.07);
    font-size: 13px;
    color: var(--text-muted);
  }

  .trust-badge .icon { font-size: 16px; }

  /* HIGHLIGHT STRIPE */
  .highlight {
    background: linear-gradient(135deg, var(--gold-light), var(--gold));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  /* FLOATING ELEMENTS */
  .floating {
    animation: float 6s ease-in-out infinite;
  }

  @keyframes float {
    0%, 100% { transform: translateY(0px); }
    50% { transform: translateY(-10px); }
  }

  /* RESPONSIVE */
  @media (max-width: 600px) {
    .services-grid { grid-template-columns: 1fr; }
    .client-card { flex-direction: column; text-align: center; }
    .client-info { text-align: center; }
  }

  /* SCROLL REVEAL */
  .reveal {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }

  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }

  /* STATS BAR */
  .stats-bar {
    display: flex;
    justify-content: center;
    gap: 0;
    flex-wrap: wrap;
    border: 1px solid rgba(201,168,76,0.12);
    border-radius: 20px;
    overflow: hidden;
    background: var(--dark3);
    margin-bottom: 80px;
  }

  .stat-item {
    flex: 1;
    min-width: 150px;
    padding: 24px;
    text-align: center;
    position: relative;
  }

  .stat-item + .stat-item::before {
    content: '';
    position: absolute;
    right: 0; top: 20%; bottom: 20%;
    width: 1px;
    background: rgba(255,255,255,0.06);
  }

  .stat-num {
    font-family: 'Tajawal', sans-serif;
    font-size: 32px;
    font-weight: 900;
    color: var(--gold);
    line-height: 1;
    margin-bottom: 4px;
  }

  .stat-label {
    font-size: 12px;
    color: var(--text-muted);
  }
</style>
</head>
<body>

<!-- ===== HERO ===== -->
<div class="hero">
  <div class="hero-bg"></div>
  <div class="hero-grid"></div>

  <div style="position:relative; z-index:1;">
    <div class="badge">عرض سعر حصري</div>

    <h1 class="hero-title">
      هويّتك البصرية<br>
      <span>بين أيدٍ محترفة</span>
    </h1>

    <p class="hero-sub">
      نقدّم لك باقة متكاملة من التصاميم الاحترافية لتعكس قوة علامتك التجارية وتترك أثراً لا يُنسى
    </p>

    <div class="client-card">
      <div>
        <div class="client-name">مُعدّ خصيصاً لك</div>
        <div class="client-label">عرض سعر موثّق · نِداد للتصاميم</div>
      </div>
      <div class="client-avatar">🎯</div>
    </div>
  </div>
</div>

<!-- ===== STATS ===== -->
<section style="padding-top: 0;">
  <div class="stats-bar reveal">
    <div class="stat-item">
      <div class="stat-num">٥</div>
      <div class="stat-label">تصاميم كاملة</div>
    </div>
    <div class="stat-item">
      <div class="stat-num">٧</div>
      <div class="stat-label">أيام تسليم</div>
    </div>
    <div class="stat-item">
      <div class="stat-num">٣</div>
      <div class="stat-label">مراجعات مجانية</div>
    </div>
    <div class="stat-item">
      <div class="stat-num">٥٠٠</div>
      <div class="stat-label">ريال فقط</div>
    </div>
  </div>
</section>

<!-- ===== SERVICES ===== -->
<section>
  <div class="section-label reveal">الخدمات المشمولة</div>
  <h2 class="section-title reveal">كل ما تحتاجه<br><span class="highlight">في باقة واحدة</span></h2>
  <p class="section-desc reveal">باقة متكاملة مصممة بدقة واحترافية عالية، شعارك جاهز وكل ما يتبقى هو إبرازه بأفضل صورة</p>

  <div class="services-grid">
    <div class="service-card reveal">
      <div class="service-icon icon-gold">💳</div>
      <div class="service-name">بزنس كارد</div>
      <div class="service-desc">بطاقة عمل احترافية تعكس هويتك وتترك انطباعاً قوياً عند كل لقاء</div>
      <div class="service-includes">
        <div class="include-item">تصميم وجهين (أمامي وخلفي)</div>
        <div class="include-item">ملفات جاهزة للطباعة بدقة عالية</div>
        <div class="include-item">صيغة PDF وPNG وAI</div>
      </div>
    </div>

    <div class="service-card reveal">
      <div class="service-icon icon-purple">📄</div>
      <div class="service-name">الأوراق الرسمية (نموذجان)</div>
      <div class="service-desc">ورقة رسمية مميزة لمراسلاتك وعروضك، تحمل هوية علامتك بشكل متقن</div>
      <div class="service-includes">
        <div class="include-item">نموذجان بتصميم مختلف</div>
        <div class="include-item">قالب Word قابل للتعديل</div>
        <div class="include-item">هيدر وفوتر احترافي</div>
      </div>
    </div>

    <div class="service-card reveal">
      <div class="service-icon icon-blue">🚪</div>
      <div class="service-name">تصميم هنقر</div>
      <div class="service-desc">لافتة هنقر للأبواب بتصميم جذاب يستقطب الانتباه ويوضح هويتك بوضوح</div>
      <div class="service-includes">
        <div class="include-item">مناسب للطباعة على الهنقر</div>
        <div class="include-item">مقاسات قياسية ومخصصة</div>
        <div class="include-item">صيغة طباعة عالية الدقة</div>
      </div>
    </div>

    <div class="service-card reveal">
      <div class="service-icon icon-green">📋</div>
      <div class="service-name">بروفايل الشركة PDF</div>
      <div class="service-desc">بروفايل احترافي يعرّف بشركتك ويُقنع عملاءك، مصمم بأسلوب عصري ومؤثر</div>
      <div class="service-includes">
        <div class="include-item">تصميم متعدد الصفحات</div>
        <div class="include-item">قالب قابل للتعديل</div>
        <div class="include-item">ملف PDF جاهز للإرسال</div>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- ===== PRICING ===== -->
<section>
  <div class="section-label reveal">التسعير والدفع</div>
  <h2 class="section-title reveal">شفافية تامة<br><span class="highlight">لا مفاجآت</span></h2>
  <p class="section-desc reveal">قيمة استثنائية بسعر منافس، مع نظام دفع مريح يضمن حقوقك وحقوقنا</p>

  <div class="pricing-wrapper">
    <div class="price-main reveal">
      <div class="price-tag">إجمالي الباقة الكاملة</div>
      <div class="price-amount">
        <span class="price-currency">﷼</span>٥٠٠
      </div>
      <div class="price-note">شامل جميع التصاميم الخمسة<br>+ ٣ مراجعات مجانية على كل تصميم</div>

      <div class="payment-steps">
        <div class="payment-step">
          <div class="step-num step-1">١</div>
          <div class="step-text">
            <strong>عربون البدء — ٢٥٠ ريال</strong><br>
            يُدفع قبل بدء العمل لتأكيد الطلب
          </div>
        </div>
        <div class="payment-step">
          <div class="step-num step-2">٢</div>
          <div class="step-text">
            <strong>باقي المبلغ — ٢٥٠ ريال</strong><br>
            بعد اعتماد التصاميم النهائية وقبل التسليم
          </div>
        </div>
      </div>
    </div>

    <div class="price-benefits reveal">
      <div class="benefit-title">ما يميّز هذه الباقة</div>
      <div class="benefit-list">
        <div class="benefit-item">
          <div class="benefit-dot">✦</div>
          <div>تصاميم مخصصة ١٠٠٪ لعلامتك التجارية، لا قوالب جاهزة</div>
        </div>
        <div class="benefit-item">
          <div class="benefit-dot">✦</div>
          <div>تسليم الملفات بجميع الصيغ المطلوبة (AI, PDF, PNG, DOCX)</div>
        </div>
        <div class="benefit-item">
          <div class="benefit-dot">✦</div>
          <div>ثلاث مراجعات مجانية لضمان رضاك التام</div>
        </div>
        <div class="benefit-item">
          <div class="benefit-dot">✦</div>
          <div>تواصل مستمر طوال مراحل التنفيذ</div>
        </div>
        <div class="benefit-item">
          <div class="benefit-dot">✦</div>
          <div>حقوق الملكية الكاملة للتصاميم تنتقل إليك</div>
        </div>
        <div class="benefit-item">
          <div class="benefit-dot">✦</div>
          <div>دعم ما بعد التسليم لمدة أسبوع</div>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- ===== TIMELINE ===== -->
<section>
  <div class="section-label reveal">مراحل التنفيذ</div>
  <h2 class="section-title reveal">كيف نعمل؟<br><span class="highlight">خطوة بخطوة</span></h2>
  <p class="section-desc reveal">عملية واضحة ومنظمة لضمان الحصول على أفضل النتائج في أقصر وقت</p>

  <div style="max-width: 520px;" class="reveal">
    <div class="timeline">
      <div class="timeline-item">
        <div class="timeline-dot"></div>
        <div class="timeline-day">اليوم ١</div>
        <div class="timeline-title">استلام العربون وبدء العمل</div>
        <div class="timeline-desc">نستلم شعارك وبياناتك، ونبدأ فوراً في تطوير مفاهيم التصميم</div>
      </div>
      <div class="timeline-item">
        <div class="timeline-dot"></div>
        <div class="timeline-day">اليوم ٢–٤</div>
        <div class="timeline-title">تقديم المسودات الأولى</div>
        <div class="timeline-desc">نرسل لك أولى التصاميم للمراجعة والتعديل حسب ملاحظاتك</div>
      </div>
      <div class="timeline-item">
        <div class="timeline-dot"></div>
        <div class="timeline-day">اليوم ٥–٦</div>
        <div class="timeline-title">التعديلات النهائية</div>
        <div class="timeline-desc">نُنجز جميع التعديلات المطلوبة حتى تحصل على رضاك الكامل</div>
      </div>
      <div class="timeline-item">
        <div class="timeline-dot"></div>
        <div class="timeline-day">اليوم ٧</div>
        <div class="timeline-title">التسليم النهائي</div>
        <div class="timeline-desc">بعد استلام المبلغ المتبقي، نسلّمك جميع الملفات بجميع الصيغ</div>
      </div>
    </div>
  </div>
</section>

<!-- ===== CTA ===== -->
<div class="cta-section">
  <h2 class="cta-title reveal">
    جاهز تبدأ؟<br>
    <span class="highlight">نحن أجهز منك!</span>
  </h2>
  <p class="cta-desc reveal">
    خطوة واحدة تفصلك عن هوية بصرية احترافية تليق بتطلعاتك — تواصل معنا الآن
  </p>

  <div style="position:relative;">
    <a href="https://wa.me/966537441043" class="btn-primary reveal">
      <span>تواصل عبر واتساب</span>
      <span>📲</span>
    </a>
  </div>

  <div class="trust-row reveal">
    <div class="trust-badge"><span class="icon">🔒</span> دفع آمن</div>
    <div class="trust-badge"><span class="icon">⚡</span> تسليم سريع</div>
    <div class="trust-badge"><span class="icon">🎨</span> تصميم احترافي</div>
    <div class="trust-badge"><span class="icon">🔄</span> مراجعات مجانية</div>
    <div class="trust-badge"><span class="icon">📁</span> ملفات كاملة</div>
  </div>
</div>

<!-- ===== FOOTER ===== -->
<footer>
  <p>صُمِّم بـ ♥ بواسطة <span>نِداد للتصاميم والجرافيكس</span></p>
  <p style="margin-top: 8px;">📞 <span dir="ltr">+966 537 441 043</span></p>
</footer>

<script>
  // Scroll reveal
  const revealElements = document.querySelectorAll('.reveal');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry, i) => {
      if (entry.isIntersecting) {
        setTimeout(() => {
          entry.target.classList.add('visible');
        }, i * 60);
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.1 });

  revealElements.forEach(el => observer.observe(el));
</script>
</body>
</html>
عرض سعر لـتصميم هوية بصرية 
