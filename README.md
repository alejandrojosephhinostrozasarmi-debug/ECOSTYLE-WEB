<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>EcoStyle S.L. — Diseño sostenible con alma</title>
  <meta name="description" content="EcoStyle S.L.: moda sostenible, cosmética natural y artículos eco-chic. Compra responsable con estilo." />
  <meta name="theme-color" content="#2e7d32" />
  <link rel="icon" href="https://uploads.onecompiler.io/43y7ckaug/43y7cjen9/Logo%20para%20EcoStyle%20S.png">
  <style>
    :root{
      --green-900:#1b5e20; --green-800:#2e7d32; --green-100:#e8f5e9;
      --sand:#f5f5dc; --gray:#f1f3f5; --bg:#f6f7f5; --text:#2b2b2b; --muted:#666;
      --white:#fff; --accent:#00a676; --mc:#1a237e; --paypal:#003087; --visa:#1565c0;
      --danger:#b00020;
    }
    [data-theme="dark"]{
      --bg:#121212; --text:#eaeaea; --muted:#b0b0b0; --sand:#1b1b1b; --gray:#1c1c1c;
      --white:#1e1e1e;
    }
    *{box-sizing:border-box}
    body{margin:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,'Helvetica Neue',Arial,sans-serif;background:var(--bg);color:var(--text)}
    a{text-decoration:none;color:inherit}
    .sr-only{position:absolute;left:-9999px;top:auto;width:1px;height:1px;overflow:hidden}

    /* Header */
    header{position:sticky;top:0;z-index:60;background:var(--green-800);color:#fff;box-shadow:0 6px 22px rgba(0,0,0,.15)}
    .topbar{display:flex;align-items:center;gap:16px;justify-content:space-between;padding:10px 20px;max-width:1200px;margin:auto}
    .brand{display:flex;align-items:center;gap:10px}
    .brand img{height:40px;width:auto}
    nav{display:flex;gap:16px;flex-wrap:wrap}
    nav a{color:#e9f5ec;font-weight:600}
    .actions{display:flex;gap:10px;align-items:center}
    .btn{display:inline-flex;align-items:center;gap:8px;border:none;border-radius:8px;padding:10px 14px;font-weight:700;cursor:pointer}
    .btn-primary{background:#fff;color:var(--green-800)}
    .btn-outline{background:transparent;color:#fff;border:1px solid #fff}
    .toggle-theme{background:#fff;color:var(--green-800);border:none;border-radius:8px;padding:8px 10px;cursor:pointer}

    /* Hero */
    .hero{position:relative;min-height:60vh;display:grid;place-items:center;text-align:center;color:#fff;overflow:hidden;
      background:linear-gradient(to bottom, rgba(0,0,0,.45), rgba(0,0,0,.55)),
      url('https://dv4x1avoocs0.cloudfront.net/media/blog/184-siete-claves-para-conseguir-un-estilo-eco-chic.jpg') center/cover no-repeat}
    .hero .content{position:relative;z-index:1;max-width:900px;padding:28px}
    .hero h1{font-size:clamp(30px,5.5vw,54px);margin:0 0 8px}
    .hero p{font-size:clamp(16px,2.6vw,22px);color:#e6f2e8;margin:0 0 18px}
    .hero .cta{display:flex;gap:12px;justify-content:center;flex-wrap:wrap}
    .pill{display:inline-flex;align-items:center;gap:8px;border:1px dashed #cfe8d4;background:#f7fbf8;color:var(--green-800);padding:8px 12px;border-radius:999px;font-weight:700}

    /* Sections */
    main{max-width:1200px;margin:auto}
    .section{padding:44px 20px}
    .section.sand{background:var(--sand)}
    .section.white{background:#fff}
    .section.green{background:var(--green-100)}
    .section.gray{background:var(--gray)}
    .section-header{display:flex;align-items:end;justify-content:space-between;margin-bottom:18px;gap:16px}
    .section-header h2{color:var(--green-900);margin:0}
    .muted{color:var(--muted)}

    /* Grid + Cards */
    .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:18px}
    .card{background:#fff;border-radius:14px;overflow:hidden;box-shadow:0 6px 20px rgba(0,0,0,.08)}
    .card .media{position:relative;overflow:hidden}
    .card img{width:100%;height:220px;object-fit:cover;transition:transform .25s ease;cursor:zoom-in}
    .card img:hover{transform:scale(1.12)}
    .zoom-hint{position:absolute;right:8px;bottom:8px;background:rgba(0,0,0,.55);color:#fff;padding:6px 8px;border-radius:999px;font-size:12px}
    .card .body{padding:14px}
    .price{color:var(--green-800);font-weight:800}
    .badge{display:inline-block;background:#e8f5e9;color:var(--green-800);padding:6px 10px;border-radius:999px;font-weight:700;font-size:12px}
    .row{display:flex;flex-wrap:wrap;gap:12px}

    /* Feature, testimonial */
    .feature{background:#fff;border-radius:12px;padding:18px;box-shadow:0 4px 16px rgba(0,0,0,.08)}
    .testimonial{background:#fff;border-left:6px solid var(--green-800);padding:16px;border-radius:10px;box-shadow:0 4px 16px rgba(0,0,0,.08)}

    /* Cart */
    .shopbar{position:fixed;right:20px;bottom:20px;z-index:70}
    .cart-toggle{background:var(--accent);color:#fff;border:none;border-radius:50px;padding:12px 18px;font-weight:800;box-shadow:0 6px 20px rgba(0,0,0,.2);cursor:pointer}
    .cart-panel{position:fixed;top:0;right:-420px;width:400px;max-width:90vw;height:100vh;background:#fff;box-shadow:-8px 0 28px rgba(0,0,0,.15);transition:right .35s ease;z-index:80;display:flex;flex-direction:column}
    .cart-panel.open{right:0}
    .cart-header{display:flex;justify-content:space-between;align-items:center;padding:14px 16px;border-bottom:1px solid #eee}
    .cart-items{flex:1;overflow:auto;padding:8px 12px}
    .cart-item{display:flex;gap:10px;padding:10px;border-bottom:1px dashed #eee}
    .cart-item img{width:62px;height:62px;object-fit:cover;border-radius:8px}
    .cart-footer{border-top:1px solid #eee;padding:12px}
    .total{display:flex;justify-content:space-between;font-weight:800}
    .checkout{margin-top:10px;background:var(--green-800);color:#fff;border:none;border-radius:10px;padding:12px;font-weight:800;width:100%;cursor:pointer}
    .coupon{display:flex;gap:8px;margin-top:8px}
    .coupon input{flex:1;padding:10px;border:1px solid #ddd;border-radius:8px}
    .coupon button{padding:10px 12px;border:none;background:#222;color:#fff;border-radius:8px;cursor:pointer}

    /* Payment methods */
    .paybox{margin-top:12px;border:1px solid #eee;border-radius:12px;padding:12px}
    .paygrid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}
    .paybtn{display:flex;align-items:center;justify-content:center;gap:8px;border:none;border-radius:10px;padding:12px;font-weight:800;color:#fff;cursor:pointer}
    .pay-bizum{background:var(--accent)}
    .pay-mc{background:var(--mc)}
    .pay-paypal{background:var(--paypal)}
    .pay-visa{background:var(--visa)}
    .pay-info{font-size:12px;color:#777;margin-top:8px}

    /* Image modal (zoom on click) */
    .img-modal{position:fixed;inset:0;background:rgba(0,0,0,.8);display:none;align-items:center;justify-content:center;z-index:1000}
    .img-modal.open{display:flex}
    .img-modal img{max-width:92vw;max-height:92vh;border-radius:12px}
    .img-modal .close{position:absolute;top:12px;right:18px;background:#fff;border:none;border-radius:999px;padding:8px 12px;cursor:pointer}

    /* Product modal (details) */
    .modal{position:fixed;inset:0;background:rgba(0,0,0,.5);display:none;align-items:center;justify-content:center;z-index:90}
    .modal.open{display:flex}
    .modal-card{background:#fff;border-radius:14px;max-width:900px;width:92vw;overflow:hidden;box-shadow:0 12px 40px rgba(0,0,0,.25)}
    .modal-body{display:grid;grid-template-columns:1.2fr 1fr}
    .modal-body img{width:100%;height:100%;object-fit:cover}
    .modal-content{padding:18px}
    .selector{display:flex;flex-wrap:wrap;gap:10px;margin:10px 0}
    .sel{border:1px solid #ddd;border-radius:10px;padding:8px 12px;cursor:pointer}
    .sel.active{border-color:var(--green-800);background:#eaf7ec}
    .close-x{background:transparent;border:none;font-size:24px;cursor:pointer}

    /* Footer */
    footer{background:var(--green-800);color:#fff;margin-top:0}
    .footer-inner{max-width:1200px;margin:auto;padding:24px 20px;display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:18px}
    .newsletter{display:flex;gap:8px;margin-top:10px}
    .newsletter input{flex:1;padding:10px;border:none;border-radius:8px}
    .newsletter button{padding:10px 14px;border:none;border-radius:8px;background:#fff;color:var(--green-800);font-weight:800;cursor:pointer}

    /* Promo popup */
    .promo{position:fixed;inset:0;background:rgba(0,0,0,.6);display:none;align-items:center;justify-content:center;z-index:2000}
    .promo.open{display:flex}
    .promo-card{background:#fff;border-radius:16px;padding:24px;max-width:420px;width:92vw;text-align:center;box-shadow:0 10px 32px rgba(0,0,0,.35)}
    .promo-card img{height:54px;margin-bottom:10px}
    .promo-title{color:var(--green-800);font-size:22px;margin:8px 0}
    .promo-btn{margin-top:12px;background:var(--green-800);color:#fff;border:none;border-radius:10px;padding:12px 18px;font-weight:800;cursor:pointer}
    .promo-close{margin-top:8px;background:transparent;border:none;color:#777;cursor:pointer}

    /* Cookies banner */
    .cookies{position:fixed;left:0;right:0;bottom:0;background:#fff;border-top:1px solid #eee;padding:12px 16px;display:flex;gap:12px;align-items:center;justify-content:space-between;z-index:3000;box-shadow:0 -6px 16px rgba(0,0,0,.08)}
    .cookies .text{font-size:14px;color:#333}
    .cookies .actions{display:flex;gap:8px}
    .cookies .actions button{padding:8px 12px;border:none;border-radius:8px;cursor:pointer;font-weight:700}
    .cookies-accept{background:var(--green-800);color:#fff}
    .cookies-decline{background:#eee;color:#333}

    /* Chat bot (Atención al cliente) */
    .chat-launcher{position:fixed;right:20px;bottom:84px;background:#fff;border:1px solid #eee;border-radius:999px;box-shadow:0 6px 16px rgba(0,0,0,.12);display:flex;align-items:center;gap:8px;padding:8px 12px;cursor:pointer;z-index:120}
    .chat-launcher span{font-weight:800;color:#2e7d32}
    .chat{position:fixed;right:20px;bottom:120px;width:360px;max-width:90vw;background:#fff;border:1px solid #eee;border-radius:14px;box-shadow:0 12px 32px rgba(0,0,0,.18);display:none;flex-direction:column;z-index:130}
    .chat.open{display:flex}
    .chat-header{display:flex;align-items:center;justify-content:space-between;padding:10px 12px;border-bottom:1px solid #eee}
    .chat-body{padding:10px;height:300px;overflow:auto}
    .msg{display:flex;gap:8px;margin-bottom:8px}
    .msg .bubble{padding:8px 10px;border-radius:12px;max-width:75%}
    .from-bot .bubble{background:#e8f5e9;color:#2e7d32}
    .from-user{justify-content:flex-end}
    .from-user .bubble{background:#f1f3f5}
    .chat-footer{display:flex;gap:8px;padding:10px;border-top:1px solid #eee}
    .chat-footer input{flex:1;padding:8px;border:1px solid #ddd;border-radius:8px}
    .quick-row{display:flex;flex-wrap:wrap;gap:8px;margin:6px 0}
    .quick{border:1px solid #ddd;background:#fafafa;border-radius:999px;padding:6px 10px;font-size:12px;cursor:pointer}
    .disabled{opacity:.6;pointer-events:none}
    .note{font-size:12px;color:#777;margin-top:6px}

    /* Contact form modal */
    .contact-modal{position:fixed;inset:0;background:rgba(0,0,0,.55);display:none;align-items:center;justify-content:center;z-index:140}
    .contact-modal.open{display:flex}
    .contact-card{background:#fff;border-radius:16px;max-width:680px;width:92vw;padding:18px;box-shadow:0 12px 32px rgba(0,0,0,.25)}
    .contact-card h3{margin-top:0;color:var(--green-800)}
    .form-row{display:grid;grid-template-columns:1fr 1fr;gap:12px}
    .form-row .col{display:flex;flex-direction:column;gap:6px}
    .form-row.full{grid-template-columns:1fr}
    .form-row input,.form-row textarea,.form-row select{padding:10px;border:1px solid #ddd;border-radius:8px;background:#fff;color:#333}
    .form-row textarea{min-height:120px;resize:vertical}
    .consent{display:flex;gap:8px;align-items:flex-start;margin-top:8px;font-size:13px;color:#555}
    .contact-actions{display:flex;gap:10px;margin-top:12px;justify-content:flex-end}
    .btn-secondary{background:#eee;color:#333;border:none;border-radius:8px;padding:10px 14px;cursor:pointer}
    .help{font-size:12px;color:#777}
  </style>
</head>
<body>

  <!-- Promo popup: aplica ECO10 al abrir -->
  <div class="promo" id="promoPopup" aria-label="Promoción de bienvenida">
    <div class="promo-card">
      <img src="https://uploads.onecompiler.io/43y7ckaug/43y7cjen9/Logo%20para%20EcoStyle%20S.png" alt="Logo EcoStyle" />
      <div class="promo-title">🎉 ¡Solo por hoy!</div>
      <p>🚚 Envíos gratuitos a todo Madrid</p>
      <p>🌱 10% de descuento en tu primera compra</p>
      <button class="promo-btn" onclick="document.getElementById('promoPopup').classList.remove('open');document.getElementById('couponCode').value='ECO10';applyCoupon();toggleCart(true);">Aprovechar oferta</button>
      <button class="promo-close" onclick="document.getElementById('promoPopup').classList.remove('open');">Cerrar</button>
    </div>
  </div>

  <!-- Header -->
  <header>
    <div class="topbar">
      <div class="brand">
        <img src="https://uploads.onecompiler.io/43y7ckaug/43y7cjen9/Logo%20para%20EcoStyle%20S.png" alt="Logo EcoStyle S.L.">
        <div>
          <div style="font-size:18px;font-weight:800">EcoStyle S.L.</div>
          <div class="muted" style="font-size:12px">Diseño sostenible con alma</div>
        </div>
      </div>
      <nav aria-label="Principal">
        <a href="#inicio">Inicio</a>
        <a href="#nosotros">Sobre nosotros</a>
        <a href="#productos">Productos</a>
        <a href="#coleccion">Colección</a>
        <a href="#compromiso">Compromiso</a>
        <a href="#testimonios">Testimonios</a>
        <a href="#blog">Blog</a>
        <a href="#contacto">Contacto</a>
      </nav>
      <div class="actions">
        <button class="toggle-theme" id="themeToggle" aria-label="Cambiar tema">🌙 Tema</button>
        <button class="btn btn-outline" id="openCart">🛒 Carrito</button>
        <a class="btn btn-primary" href="#productos">Comprar ahora</a>
      </div>
    </div>
  </header>

  <!-- Hero -->
  <section class="hero section" id="inicio" role="banner" aria-label="EcoStyle Hero">
    <div class="content">
      <img src="https://uploads.onecompiler.io/43y7ckaug/43y7cjen9/Logo%20para%20EcoStyle%20S.png" alt="EcoStyle S.L." style="height:64px;margin-bottom:8px">
      <h1>Transforma tu estilo. Respeta el planeta.</h1>
      <p>Moda, cosmética y hogar eco-chic para vivir con intención. Materiales reciclados, procesos limpios y diseño que enamora.</p>
      <div class="cta">
        <a href="#productos" class="btn btn-primary">Explorar productos</a>
        <a href="#coleccion" class="btn btn-outline">Ver colección</a>
      </div>
      <div class="pill" style="margin-top:12px">Envío 48h • Devoluciones 30 días • Pago seguro</div>
    </div>
  </section>

  <main>
    <!-- Sobre nosotros -->
    <section class="section sand" id="nosotros">
      <div class="section-header">
        <h2>Sobre nosotros</h2>
        <span class="muted">Misión, visión y valores</span>
      </div>
      <div class="feature">
        <p><strong>Misión:</strong> democratizar el estilo ecológico con productos bellos, funcionales y honestos.</p>
        <p><strong>Visión:</strong> liderar el cambio hacia un consumo consciente y elegante, con impacto positivo local.</p>
        <p><strong>Valores:</strong> respeto, innovación, transparencia, comunidad.</p>
      </div>
    </section>

    <!-- Productos destacados -->
    <section class="section white" id="productos">
      <div class="section-header">
        <h2>Productos destacados</h2>
        <span class="muted">Prácticos, sostenibles y con estilo</span>
      </div>
      <div class="grid">
        <!-- Champú Natural -->
        <article class="card" data-sku="COS-001">
          <div class="media">
            <img src="https://ecomunamarket.com/wp-content/uploads/2024/05/Champu-Natural-.-Osa-Natural-.-Ecomuna-Market-Costa-Rica-2.jpg" alt="Champú natural OSA con dátiles y mango" onclick="openImg(this.src)" />
            <span class="zoom-hint">Acercar</span>
          </div>
          <div class="body">
            <div class="row" style="justify-content:space-between">
              <strong>Champú Natural</strong><span class="badge">Cosmética</span>
            </div>
            <p class="muted">Con dátiles y mango. Sin sulfatos ni siliconas. Envase reciclado 100%.</p>
            <div class="row" style="justify-content:space-between;align-items:center">
              <span class="price">€9.99</span>
              <div class="row">
                <button class="btn" onclick="openModal('COS-001')">Ver</button>
                <button class="btn" onclick="addToCart('COS-001')">Añadir</button>
              </div>
            </div>
          </div>
        </article>

        <!-- Decoración Eco-Chic -->
        <article class="card" data-sku="DEC-201">
          <div class="media">
            <img src="https://dv4x1avoocs0.cloudfront.net/media/blog/184-siete-claves-para-conseguir-un-estilo-eco-chic.jpg" alt="Decoración eco-chic recibidor vintage" onclick="openImg(this.src)" />
            <span class="zoom-hint">Acercar</span>
          </div>
          <div class="body">
            <div class="row" style="justify-content:space-between">
              <strong>Set Decoración Eco‑Chic</strong><span class="badge">Hogar</span>
            </div>
            <p class="muted">Piezas hechas con madera certificada FSC y tintes al agua. Estilo cálido y funcional.</p>
            <div class="row" style="justify-content:space-between;align-items:center">
              <span class="price">€29.99</span>
              <div class="row">
                <button class="btn" onclick="openModal('DEC-201')">Ver</button>
                <button class="btn" onclick="addToCart('DEC-201')">Añadir</button>
              </div>
            </div>
          </div>
        </article>

        <!-- Kit Utensilios Bio -->
        <article class="card" data-sku="KIT-420">
          <div class="media">
            <img src="https://amazon.com/images/I/71LyX9yVt0L._AC_SY300_SX300_QL70_FMwebp_.jpg" alt="Kit utensilios ecológicos zero waste" onclick="openImg(this.src)" />
            <span class="zoom-hint">Acercar</span>
          </div>
          <div class="body">
            <div class="row" style="justify-content:space-between">
              <strong>Kit Utensilios Bio</strong><span class="badge">Cocina</span>
            </div>
            <p class="muted">Bambú, metales reutilizables y fibras naturales. Resistentes, ligeros y compostables.</p>
            <div class="row" style="justify-content:space-between;align-items:center">
              <span class="price">€14.99</span>
              <div class="row">
                <button class="btn" onclick="openModal('KIT-420')">Ver</button>
                <button class="btn" onclick="addToCart('KIT-420')">Añadir</button>
              </div>
            </div>
          </div>
        </article>
      </div>
    </section>

    <!-- Colección de moda -->
    <section class="section green" id="coleccion">
      <div class="section-header">
        <h2>Colección cápsula EcoStyle</h2>
        <span class="muted">Diseños atemporales, materiales honestos</span>
      </div>
      <div class="grid">
        <!-- Camiseta Orgánica -->
        <article class="card" data-sku="MOD-310">
          <div class="media">
            <img src="https://uttopy.com/wp-content/uploads/2019/01/Sudaderas-Sostenibles-y-Ecologicas-Cabecera-940x470.jpg" alt="Camiseta orgánica sustainability" onclick="openImg(this.src)" />
            <span class="zoom-hint">Acercar</span>
          </div>
          <div class="body">
            <div class="row" style="justify-content:space-between">
              <strong>Camiseta Orgánica</strong><span class="badge">Moda</span>
            </div>
            <p class="muted">Algodón orgánico GOTS, corte unisex y tintes naturales.</p>
            <div class="row" style="justify-content:space-between;align-items:center">
              <span class="price">€24.90</span>
              <div class="row">
                <button class="btn" onclick="openModal('MOD-310')">Ver</button>
                <button class="btn" onclick="addToCart('MOD-310')">Añadir</button>
              </div>
            </div>
          </div>
        </article>

        <!-- Vestido de Lino -->
        <article class="card" data-sku="MOD-512">
          <div class="media">
            <img src="https://fieito.com/wp-content/uploads/2024/03/vestido-corto-lino-azul-marino-roade.jpg" alt="Vestido de lino azul estilo wrap" onclick="openImg(this.src)" />
            <span class="zoom-hint">Acercar</span>
          </div>
          <div class="body">
            <div class="row" style="justify-content:space-between">
              <strong>Vestido de Lino</strong><span class="badge">Moda</span>
            </div>
            <p class="muted">Lino europeo orgánico, caída natural y transpirabilidad superior.</p>
            <div class="row" style="justify-content:space-between;align-items:center">
              <span class="price">€59.90</span>
              <div class="row">
                <button class="btn" onclick="openModal('MOD-512')">Ver</button>
                <button class="btn" onclick="addToCart('MOD-512')">Añadir</button>
              </div>
            </div>
          </div>
        </article>

        <!-- Pantalón Orgánico -->
        <article class="card" data-sku="MOD-533">
          <div class="media">
            <img src="https://tienda.oxfamintermon.org/24173-large_default/pantalon-organic-kaori-olivo-s.jpg" alt="Pantalón orgánico verde olivo" onclick="openImg(this.src)" />
            <span class="zoom-hint">Acercar</span>
          </div>
          <div class="body">
            <div class="row" style="justify-content:space-between">
              <strong>Pantalón Orgánico</strong><span class="badge">Moda</span>
            </div>
            <p class="muted">Algodón orgánico con elastano reciclado. Confort y resistencia.</p>
            <div class="row" style="justify-content:space-between;align-items:center">
              <span class="price">€44.90</span>
              <div class="row">
                <button class="btn" onclick="openModal('MOD-533')">Ver</button>
                <button class="btn" onclick="addToCart('MOD-533')">Añadir</button>
              </div>
            </div>
          </div>
        </article>

        <!-- Sudadera Reciclada -->
        <article class="card" data-sku="MOD-501">
          <div class="media">
            <img src="https://bonsaidejengibre.es/wp-content/uploads/2021/10/sudadera-QQ.jpg" alt="Sudadera reciclada azul WE ARE THE OCEAN" onclick="openImg(this.src)" />
            <span class="zoom-hint">Acercar</span>
          </div>
          <div class="body">
            <div class="row" style="justify-content:space-between">
              <strong>Sudadera Reciclada</strong><span class="badge">Moda</span>
            </div>
            <p class="muted">Algodón reciclado y PET recuperado. Corte relajado y cómodo.</p>
            <div class="row" style="justify-content:space-between;align-items:center">
              <span class="price">€39.90</span>
              <div class="row">
                <button class="btn" onclick="openModal('MOD-501')">Ver</button>
                <button class="btn" onclick="addToCart('MOD-501')">Añadir</button>
              </div>
            </div>
          </div>
        </article>
      </div>
    </section>

    <!-- Compromiso -->
    <section class="section sand" id="compromiso">
      <div class="section-header">
        <h2>Compromiso verde</h2>
        <span class="muted">Impacto real y medible</span>
      </div>
      <div class="grid">
        <div class="feature">
          <h3>Materiales y procesos</h3>
          <p class="muted">Orgánicos y reciclados certificados. Producción local y comercio justo. Tintes al agua y embalaje sin plástico.</p>
          <div class="pill">Huella reducida • Certificaciones FSC/GOTS • Comercio justo</div>
        </div>
        <div class="feature">
          <h3>Tu impacto</h3>
          <p class="muted">Donamos el 5% de beneficios a proyectos de reforestación en España. Cada compra suma.</p>
          <div class="pill">Reforestación • Economía circular • Comunidad</div>
        </div>
      </div>
    </section>

    <!-- Testimonios -->
    <section class="section gray" id="testimonios">
      <div class="section-header">
        <h2>Lo que dicen nuestros clientes</h2>
        <span class="muted">Calidad que se siente, impacto que importa</span>
      </div>
      <div class="grid">
        <div class="testimonial">“La camiseta orgánica es comodísima y el tacto es increíble. Me encanta apoyar una marca con valores.” — Sara M.</div>
        <div class="testimonial">“El set de decoración queda perfecto en mi salón. Minimalista y sostenible: justo lo que buscaba.” — Juan L.</div>
        <div class="testimonial">“Entrega rápida y empaques sin plástico. Repetiré seguro.” — Ana P.</div>
      </div>
    </section>

    <!-- Blog -->
    <section class="section white" id="blog">
      <div class="section-header">
        <h2>Blog</h2>
        <span class="muted">Historias, guía práctica y diseño consciente</span>
      </div>
      <div class="grid">
        <article class="card">
          <div class="media">
            <img src="https://dv4x1avoocs0.cloudfront.net/media/blog/184-siete-claves-para-conseguir-un-estilo-eco-chic.jpg" alt="Moda circular guía" onclick="openImg(this.src)">
          </div>
          <div class="body">
            <strong>Moda circular: guía rápida</strong>
            <p class="muted">Cómo elegir prendas que duren y reduzcan residuos. Consejos prácticos para tu armario.</p>
            <button class="btn">Leer más</button>
          </div>
        </article>
        <article class="card">
          <div class="media">
            <img src="https://ecomunamarket.com/wp-content/uploads/2024/05/Champu-Natural-.-Osa-Natural-.-Ecomuna-Market-Costa-Rica-2.jpg" alt="Cosmética natural" onclick="openImg(this.src)">
          </div>
          <div class="body">
            <strong>Cosmética natural sin falsas promesas</strong>
            <p class="muted">Ingredientes limpios y envases responsables. Lo que importa de verdad.</p>
            <button class="btn">Leer más</button>
          </div>
        </article>
        <article class="card">
          <div class="media">
            <img src="https://amazon.com/images/I/71LyX9yVt0L._AC_SY300_SX300_QL70_FMwebp_.jpg" alt="Zero waste swap kit" onclick="openImg(this.src)">
          </div>
          <div class="body">
            <strong>Zero waste en tu día a día</strong>
            <p class="muted">Sustituye plásticos por materiales duraderos. Guía para empezar sin complicarte.</p>
            <button class="btn">Leer más</button>
          </div>
        </article>
      </div>
    </section>
  </main>

  <!-- Contacto + Footer -->
  <footer id="contacto">
    <div class="footer-inner">
      <div>
        <div class="brand">
          <img src="https://uploads.onecompiler.io/43y7ckaug/43y7cjen9/Logo%20para%20EcoStyle%20S.png" alt="Logo EcoStyle S.L.">
          <div>
            <div style="font-size:18px;font-weight:800">EcoStyle S.L.</div>
            <div class="muted" style="font-size:12px">Diseño sostenible con alma</div>
          </div>
        </div>
        <p class="muted" style="margin-top:8px">Calle del Diseño Verde, 28942 Fuenlabrada, Madrid</p>
        <p class="muted">📧 contacto@ecostyle.es · 📞 +34 912 345 678</p>
        <div class="pill" style="margin-top:8px">Horario: L–V 9:00–18:00 • Soporte 24/7 vía correo</div>
      </div>
      <div>
        <strong>Atención al cliente</strong>
        <ul>
          <li><button class="btn-secondary" onclick="toggleChat(true)">Abrir bot virtual</button></li>
          <li><button class="btn-secondary" onclick="openContact()">Enviar consulta por correo</button></li>
          <li>
            <div class="help">Seguimiento de pedido</div>
            <div class="form-row full">
              <div class="col">
                <input type="text" id="trackInput" placeholder="Introduce tu Nº de pedido (p.ej. ECO-12345)">
                <button class="btn" style="margin-top:6px" onclick="trackOrder()">Consultar estado</button>
                <div id="trackMsg" class="help"></div>
              </div>
            </div>
          </li>
        </ul>
        <p class="muted note">El bot responde al instante. Si tu consulta necesita más detalle, te derivamos a correo.</p>
      </div>
      <div>
        <strong>Suscríbete</strong>
        <p class="muted">Recibe ofertas y novedades eco-chic.</p>
        <div class="newsletter">
          <input type="email" placeholder="Tu email" />
          <button>Unirme</button>
        </div>
      </div>
      <div>
        <strong>Legal</strong>
        <ul>
          <li>Aviso legal</li>
          <li>Privacidad</li>
          <li>Términos</li>
        </ul>
      </div>
    </div>
  </footer>

  <!-- Cart floating button -->
  <div class="shopbar">
    <button class="cart-toggle" id="cartToggle">🛍️ Ver carrito</button>
  </div>

  <!-- Cart panel -->
  <aside class="cart-panel" id="cartPanel" aria-label="Carrito de compra">
    <div class="cart-header">
      <strong>Tu carrito</strong>
      <button class="close-x" id="closeCart" aria-label="Cerrar carrito">✕</button>
    </div>
    <div class="cart-items" id="cartItems"></div>
    <div class="cart-footer">
      <div class="coupon">
        <input type="text" id="couponCode" placeholder="Código descuento (p.ej. ECO10)" />
        <button onclick="applyCoupon()">Aplicar</button>
      </div>
      <div style="margin-top:8px" class="muted" id="couponMsg"></div>
      <div class="total" style="margin-top:10px">
        <span>Total</span><span id="cartTotal">€0.00</span>
      </div>

      <!-- Payment methods -->
      <div class="paybox">
        <strong>Métodos de pago</strong>
        <div class="paygrid" style="margin-top:8px">
          <button class="paybtn pay-bizum" onclick="selectPay('Bizum')">💚 Bizum</button>
          <button class="paybtn pay-mc" onclick="selectPay('Mastercard')">💳 Mastercard</button>
          <button class="paybtn pay-paypal" onclick="selectPay('PayPal')">🅿️ PayPal</button>
          <button class="paybtn pay-visa" onclick="selectPay('Visa')">💳 Visa</button>
        </div>
        <div id="paySel" class="pay-info">Selecciona tu método de pago.</div>
      </div>

      <button class="checkout" onclick="checkout()">Finalizar compra</button>
      <div class="muted" style="margin-top:8px;font-size:12px">Pago simulado para demo. En producción se conectaría a pasarelas seguras.</div>
    </div>
  </aside>

  <!-- Image modal (zoom on click) -->
  <div class="img-modal" id="imgModal" onclick="closeImgModal(event)">
    <button class="close">Cerrar</button>
    <img id="imgModalSrc" src="" alt="Imagen ampliada" />
  </div>

  <!-- Product modal -->
  <div class="modal" id="modal">
    <div class="modal-card">
      <div class="cart-header">
        <strong id="mTitle">Producto</strong>
        <button class="close-x" onclick="closeModal()">✕</button>
      </div>
      <div class="modal-body">
        <img id="mImg" src="" alt="Imagen producto" />
        <div class="modal-content">
          <div id="mDesc" class="muted"></div>
          <div style="margin-top:8px"><strong id="mPrice">€0.00</strong></div>
          <div style="margin-top:12px">
            <div class="muted" style="font-size:12px">Talla</div>
            <div class="selector" id="sizeSel">
              <span class="sel">XS</span><span class="sel">S</span><span class="sel active">M</span><span class="sel">L</span><span class="sel">XL</span>
            </div>
            <div class="muted" style="font-size:12px">Color</div>
            <div class="selector" id="colorSel">
              <span class="sel active">Oliva</span><span class="sel">Arena</span><span class="sel">Grafito</span>
            </div>
          </div>
          <div class="selector">
            <span class="pill">Impacto: −2 kg CO₂</span>
            <span class="pill">Envase sin plástico</span>
          </div>
          <div class="row" style="margin-top:12px;align-items:center;justify-content:space-between">
            <button class="btn" onclick="addCurrentToCart()">Añadir al carrito</button>
            <span class="muted" style="font-size:12px">Envío 48h • Devoluciones 30 días</span>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- Cookies banner -->
  <div class="cookies" id="cookiesBar" style="display:none">
    <div class="text">Usamos cookies para ofrecer atención al cliente y mejorar tu experiencia. Acepta para activar el bot virtual.</div>
    <div class="actions">
      <button class="cookies-decline" onclick="declineCookies()">Rechazar</button>
      <button class="cookies-accept" onclick="acceptCookies()">Aceptar</button>
    </div>
  </div>

  <!-- Chat bot: Atención al cliente -->
  <div class="chat-launcher" id="chatLauncher" onclick="toggleChat(true)">
    💬 <span>Atención al cliente</span>
  </div>
  <div class="chat" id="chatBox" aria-label="Bot de Atención al Cliente">
    <div class="chat-header">
      <strong>EcoStyle Bot</strong>
      <button class="close-x" onclick="toggleChat(false)">✕</button>
    </div>
    <div class="chat-body" id="chatBody">
      <div class="msg from-bot"><div class="bubble">Hola 👋 Soy tu asistente de EcoStyle. ¿En qué te ayudo hoy?</div></div>
      <div class="quick-row" id="quickRow">
        <div class="quick" onclick="quick('envios')">Envíos y plazos</div>
        <div class="quick" onclick="quick('devoluciones')">Devoluciones</div>
        <div class="quick" onclick="quick('tallas')">Tallas y guía</div>
        <div class="quick" onclick="quick('pago')">Métodos de pago</div>
        <div class="quick" onclick="quick('cupon')">Cupones</div>
      </div>
      <div class="note" id="cookieNote">Para continuar, acepta las cookies en el banner inferior.</div>
    </div>
    <div class="chat-footer">
      <input type="text" id="chatInput" placeholder="Escribe tu pregunta..." disabled aria-label="Entrada de pregunta" />
      <button class="btn" onclick="sendMsg()" id="chatSend" disabled>Enviar</button>
    </div>
  </div>

  <!-- Contact form modal -->
  <div class="contact-modal" id="contactModal" role="dialog" aria-labelledby="contactTitle" aria-modal="true">
    <div class="contact-card">
      <h3 id="contactTitle">Atención al cliente — Envíanos tu consulta</h3>
      <div class="form-row">
        <div class="col">
          <label for="cName">Nombre</label>
          <input id="cName" type="text" placeholder="Tu nombre" required>
        </div>
        <div class="col">
          <label for="cEmail">Email</label>
          <input id="cEmail" type="email" placeholder="tu@email.com" required>
        </div>
      </div>
      <div class="form-row">
        <div class="col">
          <label for="cSubject">Asunto</label>
          <input id="cSubject" type="text" placeholder="Tema de tu consulta" required>
        </div>
        <div class="col">
          <label for="cOrder">Nº de pedido (opcional)</label>
          <input id="cOrder" type="text" placeholder="ECO-12345">
        </div>
      </div>
      <div class="form-row full">
        <div class="col">
          <label for="cMessage">Mensaje</label>
          <textarea id="cMessage" placeholder="Cuéntanos con detalle tu consulta..." required></textarea>
        </div>
      </div>
      <div class="form-row">
        <div class="col">
          <label for="cFile">Adjuntar archivo (opcional)</label>
          <input id="cFile" type="file" accept=".jpg,.jpeg,.png,.pdf">
          <div class="help">Puedes adjuntar imágenes o PDF (máx. 5MB).</div>
        </div>
        <div class="col">
          <label for="cTopic">Tipo de consulta</label>
          <select id="cTopic">
            <option>General</option>
            <option>Envíos</option>
            <option>Devoluciones</option>
            <option>Garantía</option>
            <option>Pago</option>
            <option>Producto</option>
          </select>
        </div>
      </div>
      <div class="consent">
        <input id="cConsent" type="checkbox">
        <label for="cConsent">Acepto la política de privacidad y el uso de cookies para gestionar mi consulta.</label>
      </div>
      <div class="contact-actions">
        <button class="btn-secondary" onclick="closeContact()">Cancelar</button>
        <button class="btn" onclick="sendContact()">Enviar</button>
      </div>
      <div id="contactMsg" class="help"></div>
    </div>
  </div>

  <script>
    // Tema claro/oscuro
    const themeToggle = document.getElementById('themeToggle');
    const userTheme = localStorage.getItem('eco_theme');
    if(userTheme){ document.documentElement.setAttribute('data-theme', userTheme); themeToggle.textContent = userTheme==='dark' ? '☀️ Tema' : '🌙 Tema'; }
    themeToggle.addEventListener('click', ()=>{
      const current = document.documentElement.getAttribute('data-theme') || 'light';
      const next = current==='light' ? 'dark' : 'light';
      document.documentElement.setAttribute('data-theme', next);
      localStorage.setItem('eco_theme', next);
      themeToggle.textContent = next==='dark' ? '☀️ Tema' : '🌙 Tema';
    });

    // Mostrar promo y preparar cookies al abrir
    window.addEventListener('load', ()=>{
      document.getElementById('promoPopup').classList.add('open');
      // Aplica ECO10 automáticamente (sin abrir carrito aún)
      document.getElementById('couponCode').value = 'ECO10';
      applyCoupon();
      // Cookies
      const consent = localStorage.getItem('eco_cookies');
      if(!consent){ document.getElementById('cookiesBar').style.display='flex'; disableChat(); }
      else if(consent==='accepted'){ enableChat(); }
      else { disableChat(); }
    });

    // Cookies control
    function acceptCookies(){
      localStorage.setItem('eco_cookies','accepted');
      document.getElementById('cookiesBar').style.display='none';
      enableChat();
    }
    function declineCookies(){
      localStorage.setItem('eco_cookies','declined');
      document.getElementById('cookiesBar').style.display='none';
      disableChat();
    }
    function enableChat(){
      document.getElementById('chatInput').disabled = false;
      document.getElementById('chatSend').disabled = false;
      document.getElementById('cookieNote').textContent = "Responderé al instante. Si tu consulta necesita más detalle, te derivaré a correo.";
      document.getElementById('quickRow').classList.remove('disabled');
    }
    function disableChat(){
      document.getElementById('chatInput').disabled = true;
      document.getElementById('chatSend').disabled = true;
      document.getElementById('cookieNote').textContent = "Para usar el bot, acepta las cookies en el banner inferior.";
      document.getElementById('quickRow').classList.add('disabled');
    }

    // Chat UI
    function toggleChat(open){ document.getElementById('chatBox').classList[open?'add':'remove']('open'); }
    function appendMsg(from, text){
      const body = document.getElementById('chatBody');
      const wrap = document.createElement('div');
      wrap.className = 'msg ' + (from==='bot'?'from-bot':'from-user');
      const bubble = document.createElement('div');
      bubble.className = 'bubble';
      bubble.textContent = text;
      wrap.appendChild(bubble);
      body.appendChild(wrap);
      body.scrollTop = body.scrollHeight;
    }
    function quick(type){
      const map = {
        envios: "🚚 Envíos: entregamos en 48h en Madrid. Envío gratis durante la promoción de hoy. Te avisamos por email con el tracking.",
        devoluciones: "↩️ Devoluciones: 30 días desde la recepción, sin preguntas. El producto debe estar en buen estado. Solicítalo desde tu cuenta o escríbenos.",
        tallas: "📏 Tallas: corte unisex. Revisa la guía en cada producto (modal de tallas). Si dudas entre dos, elige la mayor.",
        pago: "💳 Pago: Bizum, Mastercard, Visa y PayPal. Todos seguros y cifrados.",
        cupon: "🎟️ Cupones: usa ECO10 (10%) o STYLE5 (5%). Hoy el ECO10 se aplica al entrar."
      };
      appendMsg('user', document.querySelector(`[onclick="quick('${type}')"]`).textContent);
      setTimeout(()=>appendMsg('bot', map[type] || "¿Puedes detallar un poco más tu consulta?"), 300);
    }
    function sendMsg(){
      const input = document.getElementById('chatInput');
      const q = (input.value || "").trim();
      if(!q) return;
      appendMsg('user', q);
      input.value = "";
      // Reglas sencillas de enrutado a correo si es detallado
      const long = q.length > 200;
      const keywords = /(presupuesto|factur(a|ación)|reclamación|garantía|empresa|mayorista|personalización|incidencia|cambio de talla|pedido \d+|devolución compleja)/i;
      if(long || keywords.test(q)){
        setTimeout(()=>appendMsg('bot', "Gracias por el detalle. Para darte una solución exacta, te escribimos por correo. Por favor, envía tu consulta a contacto@ecostyle.es o usa el formulario 'Enviar consulta por correo' en Atención al cliente. Te atendemos en menos de 24h."), 400);
      } else {
        // Respuestas rápidas
        const faq = [
          {p:/env[ií]o|plazo|entrega/i, r:"Entregamos en 48h en Madrid. Hoy el envío es gratis y el 10% descuento se aplica automáticamente."},
          {p:/devoluc/i, r:"Tienes 30 días para devolver. Solicítalo desde tu cuenta o por correo y te enviamos la etiqueta."},
          {p:/talla|medida/i, r:"Corte unisex. Revisa el modal de tallas; si dudas entre dos, elige la mayor."},
          {p:/pago|bizum|paypal|visa|master/i, r:"Aceptamos Bizum, Mastercard, Visa y PayPal. En el carrito elige tu método preferido."},
          {p:/cup[oó]n|descuento/i, r:"Usa ECO10 (10%) o STYLE5 (5%). ECO10 se activa al entrar."},
          {p:/contact|correo|email/i, r:"Nuestro correo es contacto@ecostyle.es. También puedes escribirnos por el formulario de contacto."}
        ];
        const hit = faq.find(f=>f.p.test(q));
        const r = hit ? hit.r : "Te ayudo encantado. ¿Puedes darme un poco más de contexto para responderte mejor?";
        setTimeout(()=>appendMsg('bot', r), 400);
      }
    }

    // Contact form modal
    function openContact(){ document.getElementById('contactModal').classList.add('open'); }
    function closeContact(){ document.getElementById('contactModal').classList.remove('open'); document.getElementById('contactMsg').textContent = ""; }
    function sendContact(){
      const name = document.getElementById('cName').value.trim();
      const email = document.getElementById('cEmail').value.trim();
      const subject = document.getElementById('cSubject').value.trim();
      const order = document.getElementById('cOrder').value.trim();
      const message = document.getElementById('cMessage').value.trim();
      const consent = document.getElementById('cConsent').checked;
      const out = document.getElementById('contactMsg');
      if(!name || !email || !subject || !message){
        out.textContent = "Completa nombre, email, asunto y mensaje.";
        return;
      }
      if(!consent){
        out.textContent = "Debes aceptar la privacidad y cookies para enviar la consulta.";
        return;
      }
      // Simular envío: compone mailto con información básica (el adjunto no se envía por mailto; se recomienda enviar por correo)
      const body = encodeURIComponent(`Nombre: ${name}\nEmail: ${email}\nPedido: ${order || 'N/A'}\n\n${message}`);
      const mailto = `mailto:contacto@ecostyle.es?subject=${encodeURIComponent(subject)}&body=${body}`;
      out.textContent = "Tu consulta se ha preparado. Abriendo tu cliente de correo...";
      setTimeout(()=>{ window.location.href = mailto; closeContact(); alert("Gracias por tu mensaje. Te responderemos en menos de 24h."); }, 600);
    }

    // Seguimiento de pedido
    function trackOrder(){
      const v = (document.getElementById('trackInput').value || "").trim();
      const msg = document.getElementById('trackMsg');
      if(!v){ msg.textContent = "Introduce tu número de pedido (p.ej. ECO-12345)."; return; }
      // Simulación simple de estados
      const steps = ["Recibido", "Preparando", "En tránsito", "Entregado"];
      const idx = Math.min(steps.length-1, Math.floor(Math.random()*steps.length));
      msg.textContent = `Estado: ${steps[idx]}. Si necesitas más detalle, contáctanos con tu número de seguimiento.`;
    }

    // Catálogo con URLs correctas
    const catalog = {
      "COS-001": {title:"Champú Natural", price:9.99, img:"https://ecomunamarket.com/wp-content/uploads/2024/05/Champu-Natural-.-Osa-Natural-.-Ecomuna-Market-Costa-Rica-2.jpg", desc:"Con dátiles y mango. Sin sulfatos ni siliconas. Envase reciclado.", type:"cosmetica"},
      "DEC-201": {title:"Set Decoración Eco‑Chic", price:29.99, img:"https://dv4x1avoocs0.cloudfront.net/media/blog/184-siete-claves-para-conseguir-un-estilo-eco-chic.jpg", desc:"Madera certificada FSC y tintes al agua. Estilo cálido y funcional.", type:"hogar"},
      "KIT-420": {title:"Kit Utensilios Bio", price:14.99, img:"https://amazon.com/images/I/71LyX9yVt0L._AC_SY300_SX300_QL70_FMwebp_.jpg", desc:"Bambú y fibras naturales. Resistentes, ligeros y compostables.", type:"cocina"},
      "MOD-310": {title:"Camiseta Orgánica", price:24.90, img:"https://uttopy.com/wp-content/uploads/2019/01/Sudaderas-Sostenibles-y-Ecologicas-Cabecera-940x470.jpg", desc:"Algodón orgánico GOTS, corte unisex y tintes naturales.", type:"moda"},
      "MOD-512": {title:"Vestido de Lino", price:59.90, img:"https://fieito.com/wp-content/uploads/2024/03/vestido-corto-lino-azul-marino-roade.jpg", desc:"Lino europeo orgánico, frescor natural y caída elegante.", type:"moda"},
      "MOD-533": {title:"Pantalón Orgánico", price:44.90, img:"https://tienda.oxfamintermon.org/24173-large_default/pantalon-organic-kaori-olivo-s.jpg", desc:"Algodón orgánico con elastano reciclado. Confort y resistencia.", type:"moda"},
      "MOD-501": {title:"Sudadera Reciclada", price:39.90, img:"https://bonsaidejengibre.es/wp-content/uploads/2021/10/sudadera-QQ.jpg", desc:"Algodón reciclado y PET recuperado. Corte relajado.", type:"moda"}
    };

    // Estado carrito
    let cart = [];
    let appliedCoupon = null;
    let payMethod = null;
    const coupons = { "ECO10": 0.10, "STYLE5": 0.05 };
    const fmt = v => "€" + v.toFixed(2);

    // Carrito UI
    function toggleCart(open){
      const panel = document.getElementById('cartPanel');
      panel.classList[open ? 'add' : 'remove']('open');
    }
    function addToCart(sku, qty=1, variant={}){
      const item = catalog[sku];
      if(!item) return;
      const idx = cart.findIndex(x => x.sku===sku && JSON.stringify(x.variant)===JSON.stringify(variant));
      if(idx>-1){ cart[idx].qty += qty; }
      else { cart.push({sku, title:item.title, price:item.price, img:item.img, qty, variant}); }
      renderCart();
      toggleCart(true);
    }
    function removeFromCart(i){ cart.splice(i,1); renderCart(); }
    function changeQty(i,delta){ cart[i].qty = Math.max(1, cart[i].qty + delta); renderCart(); }
    function subtotal(){ return cart.reduce((s,x)=>s + x.price*x.qty, 0); }
    function total(){ let s = subtotal(); if(appliedCoupon) s = s * (1 - appliedCoupon); return s; }
    function renderCart(){
      const box = document.getElementById('cartItems');
      box.innerHTML = cart.length ? "" : "<div class='muted' style='padding:12px'>Tu carrito está vacío.</div>";
      cart.forEach((x,i)=>{
        const v = x.variant && Object.keys(x.variant).length ? `<div style="font-size:12px;color:#777">${x.variant.talla||""} ${x.variant.color?("• "+x.variant.color):""}</div>` : "";
        const el = document.createElement('div');
        el.className = 'cart-item';
        el.innerHTML = `
          <img src="${x.img}" alt="${x.title}"/>
          <div style="flex:1">
            <strong>${x.title}</strong>
            ${v}
            <div style="font-size:12px;color:#777">${fmt(x.price)} c/u</div>
            <div class="row" style="margin-top:6px;align-items:center">
              <button class="btn" onclick="changeQty(${i},-1)">−</button>
              <span style="min-width:28px;text-align:center">${x.qty}</span>
              <button class="btn" onclick="changeQty(${i},1)">+</button>
              <span style="margin-left:auto;font-weight:800">${fmt(x.price*x.qty)}</span>
              <button class="btn" style="background:#fee;color:${'var(--danger)'};margin-left:8px" onclick="removeFromCart(${i})">Eliminar</button>
            </div>
          </div>
        `;
        box.appendChild(el);
      });
      document.getElementById('cartTotal').innerText = fmt(total());
      document.getElementById('paySel').textContent = payMethod ? ("Método seleccionado: " + payMethod) : "Selecciona tu método de pago.";
    }

    // Cupones
    function applyCoupon(){
      const code = (document.getElementById('couponCode').value || "").trim().toUpperCase();
      const msg = document.getElementById('couponMsg');
      if(coupons[code]){
        appliedCoupon = coupons[code];
        msg.textContent = `Cupón aplicado: ${code} (${Math.round(coupons[code]*100)}% de descuento)`;
      }else if(code){
        appliedCoupon = null;
        msg.textContent = "Cupón inválido. Prueba ECO10 o STYLE5.";
      }else{
        appliedCoupon = null;
        msg.textContent = "";
      }
      document.getElementById('cartTotal').innerText = fmt(total());
    }

    // Métodos de pago
    function selectPay(method){
      payMethod = method;
      renderCart();
    }

    // Checkout simulado
    function checkout(){
      if(!cart.length){ alert("Tu carrito está vacío."); return; }
      if(!payMethod){ alert("Selecciona un método de pago (Bizum, Mastercard, PayPal o Visa)."); return; }
      const lines = cart.map(x=>`${x.qty}× ${x.title}${x.variant?.talla?(" ["+x.variant.talla+"]"):""}${x.variant?.color?(" ("+x.variant.color+")"):""} — ${fmt(x.price*x.qty)}`);
      const sum = fmt(total());
      alert("Resumen de pedido:\n\n" + lines.join("\n") + "\n\nPago: " + payMethod + "\nTotal: " + sum + "\n\nGracias por elegir EcoStyle 💚");
    }

    // Modal de producto (detalles)
    let currentSKU = null;
    function openModal(sku){
      const p = catalog[sku]; if(!p) return;
      currentSKU = sku;
      document.getElementById('mTitle').innerText = p.title;
      document.getElementById('mImg').src = p.img;
      document.getElementById('mDesc').innerText = p.desc;
      document.getElementById('mPrice').innerText = fmt(p.price);
      document.getElementById('modal').classList.add('open');
      // Reset selectors
      document.querySelectorAll('#sizeSel .sel').forEach(e=>e.classList.toggle('active', e.textContent==='M'));
      document.querySelectorAll('#colorSel .sel').forEach(e=>e.classList.toggle('active', e.textContent==='Oliva'));
    }
    function closeModal(){ document.getElementById('modal').classList.remove('open'); currentSKU=null; }
    document.addEventListener('click', (e)=>{
      if(e.target.classList.contains('sel')){
        const parent = e.target.parentElement;
        parent.querySelectorAll('.sel').forEach(s=>s.classList.remove('active'));
        e.target.classList.add('active');
      }
      if(e.target.classList.contains('modal')){ closeModal(); }
    });
    function addCurrentToCart(){
      if(!currentSKU) return;
      const talla = document.querySelector('#sizeSel .sel.active')?.textContent || null;
      const color = document.querySelector('#colorSel .sel.active')?.textContent || null;
      addToCart(currentSKU, 1, {talla, color});
      closeModal();
    }

    // Imagen ampliada (zoom por clic)
    function openImg(src){
      const m = document.getElementById('imgModal');
      document.getElementById('imgModalSrc').src = src;
      m.classList.add('open');
    }
    function closeImgModal(e){
      if(e.target.id==='imgModalSrc') return; // no cerrar al clicar la imagen
      document.getElementById('imgModal').classList.remove('open');
    }

    // Cart toggles
    document.getElementById('cartToggle').addEventListener('click', ()=>toggleCart(true));
    document.getElementById('openCart').addEventListener('click', ()=>toggleCart(true));
    document.getElementById('closeCart').addEventListener('click', ()=>toggleCart(false));

    // Accesibilidad: cerrar con ESC
    document.addEventListener('keydown', (e)=>{
      if(e.key==='Escape'){ closeModal(); document.getElementById('imgModal').classList.remove('open'); toggleCart(false); }
    });
  </script>
</body>
</html>
