<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Flow — Bakes</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Bodoni+Moda:opsz,wght@6..96,600;6..96,700&family=Inter:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,400;0,600;1,400&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #fdfcf9;
      --surface: #ffffff;
      --surface-soft: #f6f3ec;
      --text: #1c1b18;
      --muted: #6b675e;
      --accent: #6d7f2a;
      --accent-dark: #4f5e1d;
      --gold: #c69f4c;
      --border: #e6e1d5;
      --danger: #b43c32;
      --shadow: 0 10px 30px rgba(28, 27, 24, 0.06);
      --radius: 14px;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.55;
      overflow-x: hidden;
    }
    img, video { max-width: 100%; display: block; }
    button, input, select, textarea { font-family: inherit; }

    /* Navbar */
    .navbar {
      position: fixed; top: 0; left: 0; right: 0; z-index: 1000;
      display: flex; align-items: center; justify-content: space-between;
      padding: 14px 5%;
      background: rgba(253, 252, 249, 0.88);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border-bottom: 1px solid rgba(230, 225, 213, 0.7);
    }
    .brand { display: inline-flex; align-items: center; gap: 10px; text-decoration: none; color: var(--text); }
    .brand-main { font-family: 'Bodoni Moda', serif; font-size: 1.85rem; font-weight: 700; letter-spacing: 0.02em; line-height: 1; }
    .brand-sub {
      position: relative; overflow: hidden;
      font-family: 'Playfair Display', serif; font-size: 0.75rem; font-weight: 600;
      letter-spacing: 0.14em; text-transform: uppercase;
      padding: 4px 11px; border-radius: 999px;
      background: rgba(255, 255, 255, 0.45);
      border: 1px solid rgba(255, 255, 255, 0.75);
      box-shadow: 0 2px 10px rgba(28, 27, 24, 0.06), inset 0 1px 0 rgba(255,255,255,0.9);
      backdrop-filter: blur(10px); -webkit-backdrop-filter: blur(10px);
      color: var(--accent-dark); transition: transform 0.28s ease;
    }
    .brand-sub::after {
      content: ""; position: absolute; inset: 0;
      background: linear-gradient(180deg, transparent 0%, rgba(109, 127, 42, 0.16) 100%);
      transform: translateY(100%); transition: transform 0.3s ease; pointer-events: none;
    }
    .brand:hover .brand-sub { transform: translateY(-3px); }
    .brand:hover .brand-sub::after { transform: translateY(0); }

    .nav-links { display: flex; align-items: center; gap: 26px; list-style: none; }
    .nav-links a { position: relative; text-decoration: none; color: var(--text); font-size: 0.92rem; font-weight: 500; padding: 4px 0; }
    .nav-links a::after {
      content: ""; position: absolute; left: 0; bottom: -2px; width: 100%; height: 1.5px;
      background: var(--accent); transform: scaleX(0); transform-origin: right; transition: transform 0.25s ease;
    }
    .nav-links a:hover::after { transform: scaleX(1); transform-origin: left; }

    .nav-actions { display: flex; align-items: center; gap: 10px; }
    .icon-btn {
      position: relative; width: 40px; height: 40px; border-radius: 50%;
      border: 1px solid var(--border); background: var(--surface);
      color: var(--text); cursor: pointer; display: grid; place-items: center; transition: all 0.2s ease;
    }
    .icon-btn:hover { border-color: var(--accent); color: var(--accent-dark); transform: translateY(-2px); }
    .badge {
      position: absolute; top: -4px; right: -4px; min-width: 18px; height: 18px; padding: 0 5px;
      border-radius: 999px; background: var(--accent); color: #fff; font-size: 0.7rem; font-weight: 600;
      display: grid; place-items: center;
    }
    .badge.dot-hide { display: none; }
    .menu-toggle { display: none; }

    /* Hero */
    .hero {
      position: relative; min-height: 92vh; padding: 120px 5% 80px;
      display: flex; align-items: center;
      background-color: #f6f1e6; background-position: center right; background-size: cover; background-repeat: no-repeat;
    }
    .hero::before {
      content: ""; position: absolute; inset: 0;
      background: linear-gradient(90deg, rgba(253,252,249,0.92) 0%, rgba(253,252,249,0.72) 45%, rgba(253,252,249,0.12) 100%);
    }
    .hero-content { position: relative; z-index: 1; max-width: 560px; }
    .hero-eyebrow {
      display: inline-block; font-size: 0.8rem; font-weight: 600; letter-spacing: 0.14em;
      text-transform: uppercase; color: var(--accent-dark); margin-bottom: 14px;
    }
    .hero h1 { font-family: 'Bodoni Moda', serif; font-size: clamp(2.5rem, 5vw, 4rem); line-height: 1.08; margin-bottom: 16px; color: var(--text); }
    .hero p { font-family: 'Playfair Display', serif; font-size: 1.15rem; color: var(--muted); margin-bottom: 28px; }

    .btn {
      display: inline-flex; align-items: center; justify-content: center; gap: 8px;
      padding: 12px 24px; border-radius: 999px; border: 1px solid transparent;
      font-size: 0.92rem; font-weight: 600; cursor: pointer; transition: all 0.2s ease; text-decoration: none;
    }
    .btn-primary { background: var(--accent); color: #fff; }
    .btn-primary:hover { background: var(--accent-dark); transform: translateY(-2px); }
    .btn-outline { background: transparent; border-color: var(--border); color: var(--text); }
    .btn-outline:hover { border-color: var(--text); }
    .btn-danger { background: var(--danger); color: #fff; }
    .btn-sm { padding: 7px 14px; font-size: 0.82rem; }

    /* Sections */
    section { padding: 76px 5%; }
    .section-head { text-align: center; max-width: 640px; margin: 0 auto 40px; }
    .section-head h2 { font-family: 'Bodoni Moda', serif; font-size: clamp(1.9rem, 3.2vw, 2.5rem); margin-bottom: 10px; }
    .section-head p { color: var(--muted); }

    .tabs { display: flex; flex-wrap: wrap; justify-content: center; gap: 10px; margin-bottom: 32px; }
    .tab-btn {
      padding: 9px 20px; border-radius: 999px; border: 1px solid var(--border);
      background: var(--surface); color: var(--text); font-size: 0.88rem; font-weight: 500; cursor: pointer; transition: all 0.2s ease;
    }
    .tab-btn.active, .tab-btn:hover { background: var(--accent); border-color: var(--accent); color: #fff; }

    .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 24px; }
    .card {
      background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius);
      overflow: hidden; box-shadow: var(--shadow); display: flex; flex-direction: column;
      transition: transform 0.25s ease, box-shadow 0.25s ease;
    }
    .card:hover { transform: translateY(-4px); box-shadow: 0 16px 36px rgba(28, 27, 24, 0.09); }
    .card-img-wrap { position: relative; aspect-ratio: 4/3; background: var(--surface-soft); overflow: hidden; }
    .card-img-wrap img { width: 100%; height: 100%; object-fit: cover; }
    .discount-pill {
      position: absolute; top: 12px; left: 12px; background: var(--accent); color: #fff;
      font-size: 0.74rem; font-weight: 600; padding: 4px 10px; border-radius: 999px;
    }
    .card-body { padding: 18px; display: flex; flex-direction: column; gap: 8px; flex: 1; }
    .card-cat { font-size: 0.74rem; text-transform: uppercase; letter-spacing: 0.1em; color: var(--accent-dark); font-weight: 600; }
    .card-title { font-family: 'Playfair Display', serif; font-size: 1.2rem; font-weight: 600; }
    .card-weight {
      display: inline-block; width: fit-content;
      font-size: 0.78rem; font-weight: 600; color: var(--accent-dark);
      background: var(--surface-soft); border: 1px solid var(--border);
      padding: 2px 9px; border-radius: 999px;
    }
    .card-ing { font-size: 0.82rem; color: var(--muted); }
    .price-row { display: flex; align-items: baseline; gap: 8px; margin-top: auto; padding-top: 8px; }
    .price-now { font-size: 1.1rem; font-weight: 700; color: var(--text); }
    .price-old { font-size: 0.88rem; color: var(--muted); text-decoration: line-through; }

    /* Modern Slider */
    .slider-section { padding: 20px 5% 60px; }
    .slider-container {
      position: relative; max-width: 1200px; margin: 0 auto;
      border-radius: 20px; overflow: hidden; border: 1px solid var(--border);
      background: #1c1b18; aspect-ratio: 16/7; box-shadow: 0 18px 45px rgba(28, 27, 24, 0.12);
    }
    .slider-track { display: flex; height: 100%; transition: transform 0.65s cubic-bezier(0.22, 1, 0.36, 1); }
    .slide { min-width: 100%; height: 100%; position: relative; }
    .slide img, .slide video { width: 100%; height: 100%; object-fit: cover; }
    .slider-btn {
      position: absolute; top: 50%; transform: translateY(-50%); z-index: 5;
      width: 48px; height: 48px; border-radius: 50%;
      border: 1px solid rgba(255,255,255,0.45);
      background: rgba(255,255,255,0.22);
      backdrop-filter: blur(12px); -webkit-backdrop-filter: blur(12px);
      color: #fff; cursor: pointer; display: grid; place-items: center;
      box-shadow: 0 8px 24px rgba(0,0,0,0.18);
      transition: all 0.25s ease;
    }
    .slider-btn:hover { background: rgba(255,255,255,0.9); color: var(--text); transform: translateY(-50%) scale(1.08); }
    .slider-btn.prev { left: 18px; }
    .slider-btn.next { right: 18px; }
    .slider-dots {
      position: absolute; bottom: 16px; left: 50%; transform: translateX(-50%); z-index: 5;
      display: flex; gap: 8px; padding: 6px 12px; border-radius: 999px;
      background: rgba(28,27,24,0.35); backdrop-filter: blur(8px);
    }
    .dot { width: 8px; height: 8px; border-radius: 50%; background: rgba(255,255,255,0.55); border: none; cursor: pointer; transition: all 0.25s ease; }
    .dot.active { background: #fff; width: 24px; border-radius: 999px; }

    /* Contact (No Image) */
    .contact-wrap {
      display: grid; grid-template-columns: 0.9fr 1.25fr; gap: 0;
      max-width: 1020px; margin: 0 auto; background: var(--surface);
      border: 1px solid var(--border); border-radius: 18px; overflow: hidden; box-shadow: var(--shadow);
    }
    .contact-info { padding: 36px; background: var(--surface-soft); display: flex; flex-direction: column; gap: 22px; justify-content: center; }
    .contact-item { display: flex; flex-direction: column; gap: 4px; }
    .contact-label { font-size: 0.76rem; text-transform: uppercase; letter-spacing: 0.08em; color: var(--accent-dark); font-weight: 600; }
    .contact-form-box { padding: 36px; }
    .contact-form-box h3 { font-family: 'Playfair Display', serif; font-size: 1.4rem; margin-bottom: 14px; }

    /* Footer */
    footer {
      padding: 40px 5%; background: var(--surface-soft); border-top: 1px solid var(--border);
      display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 16px;
    }
    .social-row { display: flex; flex-wrap: wrap; gap: 10px; }
    .social-icon-link {
      width: 40px; height: 40px; border-radius: 50%;
      border: 1px solid var(--border); background: var(--surface); color: var(--text);
      display: grid; place-items: center; text-decoration: none; transition: all 0.2s ease;
    }
    .social-icon-link:hover { border-color: var(--accent); background: var(--accent); color: #fff; transform: translateY(-2px); }

    /* Modals */
    .modal-backdrop {
      position: fixed; inset: 0; z-index: 2000;
      background: rgba(28, 27, 24, 0.55); backdrop-filter: blur(4px);
      display: none; align-items: center; justify-content: center; padding: 16px;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      width: 100%; max-width: 1120px; max-height: 92vh; overflow-y: auto;
      background: var(--bg); border-radius: 18px; border: 1px solid var(--border);
      box-shadow: 0 24px 60px rgba(0,0,0,0.22); position: relative;
    }
    .modal-narrow { max-width: 680px; }
    .modal-head {
      position: sticky; top: 0; z-index: 10;
      display: flex; align-items: center; justify-content: space-between;
      padding: 18px 24px; background: var(--surface); border-bottom: 1px solid var(--border);
    }
    .modal-head h3 { font-family: 'Bodoni Moda', serif; font-size: 1.45rem; }
    .modal-body { padding: 24px; }

    /* Success / Done Popup */
    .done-modal-card {
      max-width: 420px; text-align: center; padding: 34px 28px;
      background: var(--surface); border-radius: 22px; border: 1px solid var(--border);
      box-shadow: 0 28px 70px rgba(0,0,0,0.22);
    }
    .done-icon {
      width: 64px; height: 64px; border-radius: 50%; margin: 0 auto 16px;
      background: rgba(109, 127, 42, 0.14); color: var(--accent-dark);
      display: grid; place-items: center;
    }
    .done-modal-card h3 { font-family: 'Bodoni Moda', serif; font-size: 1.6rem; margin-bottom: 8px; }
    .done-modal-card p { font-size: 0.94rem; color: var(--muted); margin-bottom: 22px; }

    /* Image Preview Lightbox */
    .preview-backdrop { z-index: 2600; }
    .preview-box {
      max-width: 92vw; max-height: 90vh; background: var(--surface);
      border-radius: 16px; padding: 16px; border: 1px solid var(--border);
      display: flex; flex-direction: column; gap: 12px; align-items: center;
    }
    .preview-box img { max-width: 82vw; max-height: 70vh; object-fit: contain; border-radius: 10px; }

    /* Notifications List */
    .notif-item {
      padding: 14px; border-radius: 12px; border: 1px solid var(--border);
      background: var(--surface); margin-bottom: 10px;
    }
    .notif-item.unread { border-color: var(--accent); background: #f9fbf2; }
    .notif-title { font-weight: 700; font-size: 0.92rem; color: var(--accent-dark); }
    .notif-body { font-size: 0.88rem; color: var(--text); margin-top: 4px; }
    .notif-time { font-size: 0.74rem; color: var(--muted); margin-top: 6px; }

    /* Cart */
    .cart-item {
      display: grid; grid-template-columns: auto 64px 1fr auto; gap: 14px; align-items: center;
      padding: 12px 0; border-bottom: 1px solid var(--border);
    }
    .cart-item img { width: 64px; height: 64px; object-fit: cover; border-radius: 10px; }
    .qty-ctrl { display: inline-flex; align-items: center; gap: 8px; }
    .qty-ctrl button { width: 28px; height: 28px; border-radius: 50%; border: 1px solid var(--border); background: var(--surface); cursor: pointer; }
    .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin-top: 12px; }
    .field { display: flex; flex-direction: column; gap: 5px; }
    .field.full { grid-column: 1 / -1; }
    .field label { font-size: 0.82rem; font-weight: 600; color: var(--muted); }
    .field input, .field select, .field textarea {
      padding: 10px 12px; border-radius: 10px; border: 1px solid var(--border);
      background: var(--surface); font-size: 0.92rem; color: var(--text);
    }
    .field input:focus, .field select:focus, .field textarea:focus { outline: none; border-color: var(--accent); }
    .pay-info-box { padding: 14px; border-radius: 12px; background: var(--surface-soft); border: 1px solid var(--border); font-size: 0.88rem; margin-top: 10px; }

    /* Admin */
    .admin-layout { display: grid; grid-template-columns: 230px 1fr; min-height: 70vh; }
    .admin-sidebar { background: var(--surface-soft); border-right: 1px solid var(--border); padding: 16px; display: flex; flex-direction: column; gap: 6px; }
    .admin-nav-btn {
      text-align: left; padding: 10px 14px; border-radius: 10px; border: none;
      background: transparent; color: var(--text); font-size: 0.88rem; font-weight: 500; cursor: pointer; transition: all 0.2s ease;
    }
    .admin-nav-btn.active, .admin-nav-btn:hover { background: var(--accent); color: #fff; }
    .admin-main { padding: 24px; overflow-y: auto; }
    .admin-panel { display: none; }
    .admin-panel.active { display: block; }
    .admin-card { background: var(--surface); border: 1px solid var(--border); border-radius: 14px; padding: 18px; margin-bottom: 18px; }
    .order-docs-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 14px; margin-top: 12px; }
    .order-doc-card {
      background: var(--surface-soft); border: 1px solid var(--border); border-radius: 12px;
      padding: 12px; display: flex; flex-direction: column; gap: 8px;
    }
    .order-doc-card img { width: 100%; height: 150px; object-fit: cover; border-radius: 8px; border: 1px solid var(--border); background: #fff; }
    .order-doc-actions { display: flex; gap: 8px; flex-wrap: wrap; }

    .stat-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 14px; margin-bottom: 18px; }
    .stat-box { background: var(--surface); border: 1px solid var(--border); border-radius: 12px; padding: 14px; }
    .stat-label { font-size: 0.78rem; color: var(--muted); }
    .stat-val { font-size: 1.35rem; font-weight: 700; margin-top: 4px; color: var(--accent-dark); }
    table { width: 100%; border-collapse: collapse; font-size: 0.86rem; }
    th, td { text-align: left; padding: 10px 8px; border-bottom: 1px solid var(--border); vertical-align: middle; }
    th { font-weight: 600; color: var(--muted); }
    .table-wrap { overflow-x: auto; }
    .dyn-row { display: flex; gap: 8px; margin-bottom: 8px; align-items: center; }
    .dyn-row input { flex: 1; }
    canvas.chart { width: 100%; max-width: 100%; height: 260px; background: var(--surface); border: 1px solid var(--border); border-radius: 12px; }
    .toast {
      position: fixed; bottom: 24px; right: 24px; z-index: 3000;
      background: var(--text); color: #fff; padding: 12px 20px; border-radius: 999px;
      font-size: 0.88rem; font-weight: 500; opacity: 0; transform: translateY(12px); pointer-events: none; transition: all 0.25s ease;
    }
    .toast.show { opacity: 1; transform: translateY(0); }

    @media (max-width: 860px) {
      .nav-links {
        position: fixed; top: 68px; left: 0; right: 0;
        background: var(--surface); border-bottom: 1px solid var(--border);
        flex-direction: column; padding: 20px; display: none;
      }
      .nav-links.open { display: flex; }
      .menu-toggle { display: grid; }
      .contact-wrap, .admin-layout, .form-grid { grid-template-columns: 1fr; }
      .admin-sidebar { flex-direction: row; overflow-x: auto; border-right: none; border-bottom: 1px solid var(--border); }
      .admin-nav-btn { white-space: nowrap; }
      .slider-container { aspect-ratio: 16/10; }
    }
  </style>
</head>
<body>

  <!-- NAVBAR -->
  <nav class="navbar">
    <a href="#home" class="brand">
      <span class="brand-main">Flow</span>
      <span class="brand-sub">Bakes</span>
    </a>

    <ul class="nav-links" id="navLinks">
      <li><a href="#home" onclick="closeMobileMenu()">Home</a></li>
      <li><a href="#products" onclick="closeMobileMenu()">Products</a></li>
      <li><a href="#deals" onclick="closeMobileMenu()">Deals</a></li>
      <li><a href="#contact" onclick="closeMobileMenu()">Contact</a></li>
    </ul>

    <div class="nav-actions">
      <button class="icon-btn" title="Notifications" onclick="openNotifications()">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M18 8a6 6 0 0 0-12 0c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 0 1-3.46 0"/></svg>
        <span class="badge dot-hide" id="notifBadge">0</span>
      </button>
      <button class="icon-btn" title="Cart" onclick="openCart()">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="9" cy="21" r="1"/><circle cx="20" cy="21" r="1"/><path d="M1 1h4l2.7 13.4a2 2 0 0 0 2 1.6h9.7a2 2 0 0 0 2-1.6L23 6H6"/></svg>
        <span class="badge" id="cartBadge">0</span>
      </button>
      <button class="icon-btn" title="Admin Panel" onclick="openAdmin()">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
      </button>
      <button class="icon-btn menu-toggle" title="Menu" onclick="document.getElementById('navLinks').classList.toggle('open')">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg>
      </button>
    </div>
  </nav>

  <!-- HOME -->
  <header class="hero" id="home">
    <div class="hero-content">
      <span class="hero-eyebrow" id="homeEyebrow">Artisan Bakery</span>
      <h1 id="homeTitle">Crafted Fresh, Served Warm</h1>
      <p id="homeSubtitle">Signature pistachio mithai, flaky savories, decadent desserts, and handcrafted drinks baked daily.</p>
      <a href="#products" class="btn btn-primary">Explore Menu</a>
    </div>
  </header>

  <!-- PRODUCTS -->
  <section id="products">
    <div class="section-head">
      <h2 id="productsTitle">Our Products</h2>
      <p id="productsSubtitle">Browse Savory, Dessert, and Drink selections — freshly prepared with premium ingredients.</p>
    </div>
    <div class="tabs" id="categoryTabs"></div>
    <div class="grid" id="productsGrid"></div>
  </section>

  <!-- SLIDER -->
  <div class="slider-section" id="sliderSection">
    <div class="slider-container">
      <div class="slider-track" id="sliderTrack"></div>
      <button class="slider-btn prev" aria-label="Previous Slide" onclick="moveSlide(-1)">
        <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><polyline points="15 18 9 12 15 6"/></svg>
      </button>
      <button class="slider-btn next" aria-label="Next Slide" onclick="moveSlide(1)">
        <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><polyline points="9 18 15 12 9 6"/></svg>
      </button>
      <div class="slider-dots" id="sliderDots"></div>
    </div>
  </div>

  <!-- DEALS -->
  <section id="deals">
    <div class="section-head">
      <h2 id="dealsTitle">Exclusive Deals</h2>
      <p id="dealsSubtitle">Curated bakery bundles crafted for gatherings and sweet cravings.</p>
    </div>
    <div class="grid" id="dealsGrid"></div>
  </section>

  <!-- CONTACT (No Image) -->
  <section id="contact">
    <div class="section-head">
      <h2 id="contactTitle">Visit or Reach Us</h2>
      <p id="contactSubtitle">Orders, custom cakes, complaints, and catering inquiries are always welcome.</p>
    </div>
    <div class="contact-wrap">
      <div class="contact-info">
        <div class="contact-item">
          <span class="contact-label">Email</span>
          <span id="contactEmail">hello@flowbakes.com</span>
        </div>
        <div class="contact-item">
          <span class="contact-label">Phone</span>
          <span id="contactPhone">+92 300 0000000</span>
        </div>
        <div class="contact-item" id="contactAddressWrap">
          <span class="contact-label">Address</span>
          <span id="contactAddress">Main Boulevard, Bakery District</span>
        </div>
      </div>
      <div class="contact-form-box">
        <h3>Send us a Message or Complaint</h3>
        <form id="contactForm" onsubmit="submitContactMessage(event)">
          <div class="form-grid">
            <div class="field"><label>Your Name *</label><input required id="msgName" placeholder="Full Name" /></div>
            <div class="field"><label>Email *</label><input required type="email" id="msgEmail" placeholder="you@example.com" /></div>
            <div class="field full"><label>Phone Number *</label><input required id="msgPhone" placeholder="03001234567" /></div>
            <div class="field full"><label>Message / Complaint *</label><textarea required id="msgBody" rows="4" placeholder="Write your message or complaint here..."></textarea></div>
          </div>
          <button type="submit" class="btn btn-primary" style="width:100%;margin-top:16px;">Send Message</button>
        </form>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <div>
      <strong style="font-family:'Bodoni Moda',serif;font-size:1.25rem;">Flow Bakes</strong>
      <p style="font-size:0.84rem;color:var(--muted);">Freshly baked daily with care.</p>
    </div>
    <div class="social-row" id="footerSocials"></div>
  </footer>

  <!-- PROFESSIONAL DONE POPUP -->
  <div class="modal-backdrop" id="doneModal" style="z-index:2500;">
    <div class="done-modal-card">
      <div class="done-icon">
        <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg>
      </div>
      <h3 id="doneTitle">Done!</h3>
      <p id="doneMsg">Your request has been completed successfully.</p>
      <button class="btn btn-primary" style="min-width:160px;" onclick="closeModal('doneModal')">OK</button>
    </div>
  </div>

  <!-- IMAGE PREVIEW LIGHTBOX -->
  <div class="modal-backdrop preview-backdrop" id="previewModal" onclick="if(event.target===this) closeModal('previewModal')">
    <div class="preview-box">
      <div style="width:100%;display:flex;justify-content:space-between;align-items:center;gap:16px;">
        <strong id="previewTitle">Preview</strong>
        <button class="icon-btn" onclick="closeModal('previewModal')">&times;</button>
      </div>
      <img id="previewImg" src="" alt="Preview" />
      <button class="btn btn-primary btn-sm" id="previewDownloadBtn">Download Image</button>
    </div>
  </div>

  <!-- NOTIFICATIONS MODAL -->
  <div class="modal-backdrop" id="notifModal">
    <div class="modal modal-narrow" style="max-width:480px;">
      <div class="modal-head">
        <h3>Order Notifications</h3>
        <button class="icon-btn" onclick="closeModal('notifModal')">&times;</button>
      </div>
      <div class="modal-body" id="notifList"></div>
    </div>
  </div>

  <!-- CART MODAL -->
  <div class="modal-backdrop" id="cartModal">
    <div class="modal modal-narrow">
      <div class="modal-head">
        <h3>Your Cart & Checkout</h3>
        <button class="icon-btn" onclick="closeModal('cartModal')">&times;</button>
      </div>
      <div class="modal-body">
        <div id="cartItemsList"></div>
        <div id="cartTotals" style="margin:14px 0;font-size:0.94rem;"></div>
        <form id="checkoutForm" onsubmit="placeOrder(event)">
          <h4 style="margin-top:18px;font-family:'Playfair Display',serif;">Customer Details</h4>
          <div class="form-grid">
            <div class="field"><label>Full Name *</label><input required id="custName" /></div>
            <div class="field"><label>Phone Number *</label><input required id="custPhone" placeholder="03001234567" /></div>
            <div class="field"><label>Province *</label>
              <select required id="custProvince">
                <option value="">Select Province</option>
                <option value="Punjab">Punjab</option>
                <option value="Sindh">Sindh</option>
                <option value="Khyber Pakhtunkhwa">Khyber Pakhtunkhwa</option>
                <option value="Balochistan">Balochistan</option>
                <option value="Islamabad Capital Territory">Islamabad Capital Territory</option>
                <option value="Gilgit-Baltistan">Gilgit-Baltistan</option>
                <option value="Azad Jammu & Kashmir">Azad Jammu & Kashmir</option>
              </select>
            </div>
            <div class="field"><label>District *</label><input required id="custDistrict" placeholder="Enter district" /></div>
            <div class="field"><label>City *</label><input required id="custCity" placeholder="Enter city" /></div>
            <div class="field"><label>Payment Method *</label>
              <select required id="custPayment" onchange="renderPaymentHint()">
                <option value="COD">Cash on Delivery (COD)</option>
              </select>
            </div>
            <div class="field full"><label>Full Address *</label><textarea required id="custAddress" rows="2" placeholder="House / Street / Area / Landmark"></textarea></div>
          </div>
          <div id="paymentHintBox"></div>
          <div class="field full" id="screenshotField" style="display:none;margin-top:12px;">
            <label>Payment Screenshot (Mandatory for Online Payment) *</label>
            <input type="file" id="custScreenshot" accept="image/*" />
          </div>
          <button type="submit" class="btn btn-primary" style="width:100%;margin-top:18px;">Place Order & Download Receipt Image</button>
        </form>
      </div>
    </div>
  </div>

  <!-- ADMIN AUTH MODAL -->
  <div class="modal-backdrop" id="authModal">
    <div class="modal modal-narrow" style="max-width:420px;">
      <div class="modal-head">
        <h3 id="authTitle">Admin Login</h3>
        <button class="icon-btn" onclick="closeModal('authModal')">&times;</button>
      </div>
      <div class="modal-body">
        <p id="authDesc" style="font-size:0.86rem;color:var(--muted);margin-bottom:14px;"></p>
        <form onsubmit="submitAdminAuth(event)">
          <div class="field">
            <label>Username *</label>
            <input required id="authUser" autocomplete="username" />
          </div>
          <div class="field" style="margin-top:12px;">
            <label>Password *</label>
            <div style="display:flex;gap:8px;align-items:center;">
              <input required type="password" id="authPass" style="flex:1;" autocomplete="current-password" />
              <button type="button" class="btn btn-outline btn-sm" id="pwToggleBtn" onclick="toggleAuthPw()">Show</button>
            </div>
            <small style="color:var(--muted);font-size:0.76rem;">8–16 chars: A–Z, a–z, 0–9, and @, ., or #</small>
          </div>
          <button type="submit" class="btn btn-primary" style="width:100%;margin-top:16px;" id="authSubmitBtn">Continue</button>
        </form>
      </div>
    </div>
  </div>

  <!-- ADMIN PANEL MODAL -->
  <div class="modal-backdrop" id="adminModal">
    <div class="modal">
      <div class="modal-head">
        <h3>Flow Bakes — Admin Panel</h3>
        <div style="display:flex;gap:8px;align-items:center;">
          <button class="btn btn-outline btn-sm" onclick="logoutAdmin()">Logout</button>
          <button class="icon-btn" onclick="closeModal('adminModal')">&times;</button>
        </div>
      </div>
      <div class="admin-layout">
        <aside class="admin-sidebar">
          <button class="admin-nav-btn active" onclick="switchAdminTab('sections', this)">Sections</button>
          <button class="admin-nav-btn" onclick="switchAdminTab('addProduct', this)">Add Products</button>
          <button class="admin-nav-btn" onclick="switchAdminTab('productsAdmin', this)">Products Dashboard</button>
          <button class="admin-nav-btn" onclick="switchAdminTab('discounts', this)">Discounts & Delivery</button>
          <button class="admin-nav-btn" onclick="switchAdminTab('dealsAdmin', this)">Deals Dashboard</button>
          <button class="admin-nav-btn" onclick="switchAdminTab('sliderAdmin', this)">Slider Dashboard</button>
          <button class="admin-nav-btn" onclick="switchAdminTab('ordersAdmin', this)">Orders Dashboard</button>
          <button class="admin-nav-btn" onclick="switchAdminTab('messagesAdmin', this)">Message Dashboard</button>
          <button class="admin-nav-btn" onclick="switchAdminTab('invoice', this)">Invoice & Graph</button>
          <button class="admin-nav-btn" onclick="switchAdminTab('payments', this)">Payment Methods</button>
          <button class="admin-nav-btn" onclick="switchAdminTab('socials', this)">Social Links</button>
          <button class="admin-nav-btn" onclick="switchAdminTab('contactAdmin', this)">Contact Dashboard</button>
        </aside>

        <div class="admin-main">
          <!-- Sections -->
          <div class="admin-panel active" id="panel-sections">
            <h3>Edit Section Text & Images</h3>
            <div class="admin-card">
              <h4>Home Section</h4>
              <div class="form-grid">
                <div class="field"><label>Title</label><input id="edHomeTitle" /></div>
                <div class="field"><label>Eyebrow</label><input id="edHomeEyebrow" /></div>
                <div class="field full"><label>Subtitle</label><input id="edHomeSubtitle" /></div>
                <div class="field full"><label>Background Image (from device)</label><input type="file" accept="image/*" id="edHomeImg" /></div>
              </div>
            </div>
            <div class="admin-card">
              <h4>Products / Deals / Contact Headings</h4>
              <div class="form-grid">
                <div class="field"><label>Products Title</label><input id="edProductsTitle" /></div>
                <div class="field"><label>Products Subtitle</label><input id="edProductsSubtitle" /></div>
                <div class="field"><label>Deals Title</label><input id="edDealsTitle" /></div>
                <div class="field"><label>Deals Subtitle</label><input id="edDealsSubtitle" /></div>
                <div class="field"><label>Contact Title</label><input id="edContactTitle" /></div>
                <div class="field"><label>Contact Subtitle</label><input id="edContactSubtitle" /></div>
              </div>
            </div>
            <button class="btn btn-primary" onclick="saveSections()">Save All Sections</button>
          </div>

          <!-- Add Products -->
          <div class="admin-panel" id="panel-addProduct">
            <h3>Add New Product</h3>
            <div class="admin-card">
              <div class="form-grid">
                <div class="field"><label>Product Name *</label><input id="newProdName" /></div>
                <div class="field"><label>Category (write or choose) *</label>
                  <input list="catList" id="newProdCat" placeholder="Savory, Dessert, Drink..." />
                  <datalist id="catList"></datalist>
                </div>
                <div class="field"><label>Initial Cost (Admin) *</label><input type="number" id="newProdInit" min="0" /></div>
                <div class="field"><label>Final Cost (Customer) *</label><input type="number" id="newProdFinal" min="0" /></div>
                <div class="field"><label>Weight / Quantity (Optional — e.g. 500g, 1 kg)</label><input type="text" id="newProdQty" placeholder="e.g. 500g, 1 kg, 250ml" /></div>
                <div class="field"><label>Product Image (from device)</label><input type="file" accept="image/*" id="newProdImg" /></div>
              </div>
              <div style="margin-top:14px;">
                <label style="font-size:0.82rem;font-weight:600;color:var(--muted);">Ingredients (Optional — min 1, add more)</label>
                <div id="newProdIngredients" style="margin-top:6px;"></div>
                <button type="button" class="btn btn-outline btn-sm" onclick="addIngredientInput('newProdIngredients')">+ Add Ingredient</button>
              </div>
              <button class="btn btn-primary" style="margin-top:16px;" onclick="publishProduct()">Publish Product</button>
            </div>
            <div class="admin-card">
              <h4>Add New Category (Optional)</h4>
              <div class="dyn-row">
                <input id="newCatInput" placeholder="e.g. Breads, Gift Boxes" />
                <button class="btn btn-primary btn-sm" onclick="addCategory()">Save Category</button>
              </div>
            </div>
          </div>

          <!-- Products Admin -->
          <div class="admin-panel" id="panel-productsAdmin">
            <h3>Manage Products</h3>
            <div class="admin-card table-wrap">
              <table>
                <thead><tr><th>Name</th><th>Category</th><th>Init Cost</th><th>Final Cost</th><th>Discount %</th><th>Weight / Qty</th><th>Actions</th></tr></thead>
                <tbody id="adminProductsTable"></tbody>
              </table>
            </div>
          </div>

          <!-- Discounts -->
          <div class="admin-panel" id="panel-discounts">
            <h3>Category Discounts & Delivery Charges</h3>
            <div class="admin-card">
              <div id="catDiscountList"></div>
              <div class="field" style="margin-top:14px;max-width:260px;">
                <label>Delivery Charges (PKR)</label>
                <input type="number" id="edDeliveryCharge" min="0" />
              </div>
              <button class="btn btn-primary" style="margin-top:14px;" onclick="saveDiscounts()">Save Discounts & Delivery</button>
            </div>
          </div>

          <!-- Deals Admin -->
          <div class="admin-panel" id="panel-dealsAdmin">
            <h3>Deals Dashboard (Min 1, Unlimited Max)</h3>
            <div class="admin-card">
              <div class="form-grid">
                <div class="field"><label>Deal Name *</label><input id="newDealName" /></div>
                <div class="field"><label>Deal Price *</label><input type="number" id="newDealPrice" min="0" /></div>
                <div class="field full"><label>Description</label><input id="newDealDesc" /></div>
                <div class="field full"><label>Image (from device)</label><input type="file" accept="image/*" id="newDealImg" /></div>
              </div>
              <button class="btn btn-primary" style="margin-top:12px;" onclick="addDeal()">Add Deal</button>
            </div>
            <div id="adminDealsList"></div>
          </div>

          <!-- Slider Admin -->
          <div class="admin-panel" id="panel-sliderAdmin">
            <h3>Slider Dashboard</h3>
            <div class="admin-card">
              <label style="display:flex;align-items:center;gap:8px;font-weight:600;cursor:pointer;">
                <input type="checkbox" id="sliderEnabledToggle" onchange="toggleSliderEnabled()" />
                Show Slider after Products section
              </label>
            </div>
            <div class="admin-card">
              <div class="form-grid">
                <div class="field"><label>Media Type</label>
                  <select id="newSlideType"><option value="image">Image</option><option value="video">Video</option></select>
                </div>
                <div class="field"><label>Paste URL (optional)</label><input id="newSlideUrl" placeholder="https://..." /></div>
                <div class="field full"><label>Or Select from Device</label><input type="file" id="newSlideFile" accept="image/*,video/*" /></div>
              </div>
              <button class="btn btn-primary" style="margin-top:12px;" onclick="addSlide()">Add Slide</button>
            </div>
            <div id="adminSlidesList"></div>
          </div>

          <!-- Orders Admin -->
          <div class="admin-panel" id="panel-ordersAdmin">
            <h3>Orders Dashboard</h3>
            <div class="admin-card">
              <div class="field" style="max-width:320px;">
                <label>Search by Customer Phone Number</label>
                <input id="orderSearchPhone" placeholder="Enter phone number..." oninput="renderAdminOrders()" />
              </div>
            </div>
            <div id="adminOrdersList"></div>
          </div>

          <!-- Message Dashboard -->
          <div class="admin-panel" id="panel-messagesAdmin">
            <h3>Message Dashboard (Customer Messages & Complaints)</h3>
            <div id="adminMessagesList"></div>
          </div>

          <!-- Invoice -->
          <div class="admin-panel" id="panel-invoice">
            <h3>Invoice & Profit Graph</h3>
            <div class="admin-card" style="display:flex;flex-wrap:wrap;gap:10px;align-items:end;">
              <button class="btn btn-outline btn-sm" onclick="renderInvoice(1)">1 Month</button>
              <button class="btn btn-outline btn-sm" onclick="renderInvoice(2)">2 Months</button>
              <button class="btn btn-outline btn-sm" onclick="renderInvoice(6)">6 Months</button>
              <div class="field"><label>From (DD-MM-YYYY)</label><input id="invFrom" placeholder="01-12-2026" /></div>
              <div class="field"><label>To (DD-MM-YYYY)</label><input id="invTo" placeholder="31-12-2026" /></div>
              <button class="btn btn-primary btn-sm" onclick="renderInvoice(0)">Apply Range</button>
            </div>
            <div class="stat-grid" id="invoiceStats"></div>
            <canvas id="profitChart" class="chart" width="800" height="260"></canvas>
          </div>

          <!-- Payments -->
          <div class="admin-panel" id="panel-payments">
            <h3>Payment Methods (Min 1, Max 2 each)</h3>
            <div class="admin-card">
              <h4>Mobile Accounts</h4>
              <div id="mobileAccountsList"></div>
              <button class="btn btn-outline btn-sm" onclick="addPaymentAccount('mobile')">+ Add Mobile Account</button>
            </div>
            <div class="admin-card">
              <h4>Bank Accounts</h4>
              <div id="bankAccountsList"></div>
              <button class="btn btn-outline btn-sm" onclick="addPaymentAccount('bank')">+ Add Bank Account</button>
            </div>
            <button class="btn btn-primary" onclick="savePaymentAccounts()">Save Payment Methods</button>
          </div>

          <!-- Socials -->
          <div class="admin-panel" id="panel-socials">
            <h3>Social Links (Icons automatically appear in Footer)</h3>
            <div class="admin-card">
              <div class="form-grid">
                <div class="field"><label>Platform Name (WhatsApp, Instagram, Facebook, TikTok, YouTube...)</label><input id="newSocialName" /></div>
                <div class="field"><label>URL or Phone Number (for WhatsApp)</label><input id="newSocialUrl" placeholder="https://... or +92300..." /></div>
              </div>
              <button class="btn btn-primary" style="margin-top:12px;" onclick="addSocial()">Add Social Link</button>
            </div>
            <div id="adminSocialsList"></div>
          </div>

          <!-- Contact Admin -->
          <div class="admin-panel" id="panel-contactAdmin">
            <h3>Contact Details</h3>
            <div class="admin-card">
              <div class="form-grid">
                <div class="field"><label>Email</label><input id="edContactEmail" /></div>
                <div class="field"><label>Phone Number</label><input id="edContactPhone" /></div>
                <div class="field full"><label>Address (Optional)</label><input id="edContactAddress" /></div>
              </div>
              <button class="btn btn-primary" style="margin-top:14px;" onclick="saveContact()">Save Contact</button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div class="toast" id="toast"></div>

  <script>
    const API_BASE = "https://api.flowbakes.com";

    const DEFAULT_STATE = {
      sections: {
        homeEyebrow: "Artisan Bakery",
        homeTitle: "Crafted Fresh, Served Warm",
        homeSubtitle: "Signature pistachio mithai, flaky savories, decadent desserts, and handcrafted drinks baked daily.",
        homeImage: "Pistachio Barfi on Marble Board.png",
        productsTitle: "Our Products",
        productsSubtitle: "Browse Savory, Dessert, and Drink selections — freshly prepared with premium ingredients.",
        dealsTitle: "Exclusive Deals",
        dealsSubtitle: "Curated bakery bundles crafted for gatherings and sweet cravings.",
        contactTitle: "Visit or Reach Us",
        contactSubtitle: "Orders, custom cakes, complaints, and catering inquiries are always welcome."
      },
      contact: { email: "hello@flowbakes.com", phone: "+92 300 0000000", address: "Main Boulevard, Bakery District" },
      categories: ["Savory", "Dessert", "Drink"],
      categoryDiscounts: { Savory: 0, Dessert: 0, Drink: 0 },
      deliveryCharge: 200,
      products: [
        { id: "p1", name: "Belgian Chocolate Cake", category: "Dessert", initCost: 1100, finalCost: 2200, discount: 10, weight: "1 kg", ingredients: ["Dark Chocolate", "Butter", "Cocoa"], image: "https://images.unsplash.com/photo-1578985545062-69928b1d9587?auto=format&fit=crop&w=800&q=80" },
        { id: "p2", name: "Berry Glaze Cheesecake", category: "Dessert", initCost: 850, finalCost: 1650, discount: 0, weight: "750g", ingredients: ["Cream Cheese", "Mixed Berries", "Biscuit Base"], image: "https://images.unsplash.com/photo-1533134242443-d4fd215305ad?auto=format&fit=crop&w=800&q=80" },
        { id: "p3", name: "Butter Croissant", category: "Savory", initCost: 160, finalCost: 340, discount: 0, weight: "120g", ingredients: ["Laminated Dough", "French Butter"], image: "https://images.unsplash.com/photo-1555507036-ab1f4038808a?auto=format&fit=crop&w=800&q=80" },
        { id: "p4", name: "Chicken Puff Pastry", category: "Savory", initCost: 190, finalCost: 380, discount: 5, weight: "150g", ingredients: ["Flaky Pastry", "Spiced Chicken", "Herbs"], image: "https://images.unsplash.com/photo-1626082927389-6cd097cdc6ec?auto=format&fit=crop&w=800&q=80" },
        { id: "p5", name: "Iced Caramel Latte", category: "Drink", initCost: 180, finalCost: 460, discount: 0, weight: "350ml", ingredients: ["Espresso", "Cold Milk", "Caramel Drizzle"], image: "https://images.unsplash.com/photo-1517701550927-30cf4ba1dba5?auto=format&fit=crop&w=800&q=80" },
        { id: "p6", name: "Matcha Cream Frappe", category: "Drink", initCost: 220, finalCost: 540, discount: 0, weight: "400ml", ingredients: ["Matcha", "Milk", "Whipped Cream"], image: "https://images.unsplash.com/photo-1515823064-d6e0c04616a7?auto=format&fit=crop&w=800&q=80" }
      ],
      deals: [
        { id: "d1", name: "Afternoon Tea Box", price: 2150, desc: "2 Butter Croissants + 2 Iced Caramel Lattes + 1 Pastry Slice", image: "https://images.unsplash.com/photo-1486427944299-d1955d23e34d?auto=format&fit=crop&w=800&q=80" },
        { id: "d2", name: "Weekend Dessert Duo", price: 3400, desc: "Belgian Chocolate Cake + Berry Glaze Cheesecake", image: "https://images.unsplash.com/photo-1563729784474-d77dbb933a9e?auto=format&fit=crop&w=800&q=80" }
      ],
      sliderEnabled: true,
      slides: [
        { id: "s1", type: "image", src: "https://images.unsplash.com/photo-1517433670267-08bbd4be890f?auto=format&fit=crop&w=1400&q=80" },
        { id: "s2", type: "video", src: "https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4" },
        { id: "s3", type: "image", src: "https://images.unsplash.com/photo-1551024601-bec78aea704b?auto=format&fit=crop&w=1400&q=80" }
      ],
      mobileAccounts: [{ name: "JazzCash", number: "03000000000" }],
      bankAccounts: [{ name: "Flow Bakes", id: "PK00BANK0000000000" }],
      socials: [],
      orders: [],
      messages: [],
      notifications: []
    };

    let state = structuredClone(DEFAULT_STATE);
    let cart = [];
    let activeCat = "All";
    let slideIdx = 0;
    let authMode = "login";
    let adminToken = sessionStorage.getItem("flow_admin_token") || "";

    function showDonePopup(title, message) {
      document.getElementById("doneTitle").textContent = title;
      document.getElementById("doneMsg").textContent = message;
      document.getElementById("doneModal").classList.add("open");
    }

    function openImagePreview(src, title, filename) {
      document.getElementById("previewTitle").textContent = title;
      document.getElementById("previewImg").src = src;
      document.getElementById("previewDownloadBtn").onclick = () => downloadDataUrl(src, filename);
      document.getElementById("previewModal").classList.add("open");
    }

    function getSeenNotifs() {
      try { return JSON.parse(sessionStorage.getItem("flow_seen_notifs") || "[]"); }
      catch { return []; }
    }
    function markAllNotifsSeen() {
      const ids = (state.notifications || []).map(n => n.id);
      sessionStorage.setItem("flow_seen_notifs", JSON.stringify(ids));
      updateNotifBadge();
    }
    function updateNotifBadge() {
      const seen = getSeenNotifs();
      const unreadCount = (state.notifications || []).filter(n => !seen.includes(n.id)).length;
      const badge = document.getElementById("notifBadge");
      if (unreadCount > 0) {
        badge.textContent = unreadCount;
        badge.classList.remove("dot-hide");
      } else {
        badge.classList.add("dot-hide");
      }
    }
    async function openNotifications() {
      await loadFromCloudflare();
      const list = state.notifications || [];
      const seen = getSeenNotifs();
      document.getElementById("notifList").innerHTML = list.length ? list.map(n =>
        `<div class="notif-item ${seen.includes(n.id) ? "" : "unread"}">
          <div class="notif-title">${n.title}</div>
          <div class="notif-body">${n.message}</div>
          <div class="notif-time">${new Date(n.date).toLocaleString()}</div>
        </div>`
      ).join("") : `<p style="color:var(--muted);">No order notifications yet.</p>`;
      document.getElementById("notifModal").classList.add("open");
      markAllNotifsSeen();
    }

    async function loadFromCloudflare() {
      try {
        const res = await fetch(`${API_BASE}/api/state`);
        if (!res.ok) return;
        const remote = await res.json();
        if (remote) {
          state = { ...DEFAULT_STATE, ...remote };
          if (!Array.isArray(state.notifications)) state.notifications = [];
          renderAll();
        }
      } catch {}
    }

    async function saveState() {
      renderAll();
      if (!adminToken) return;
      try {
        const res = await fetch(`${API_BASE}/api/state`, {
          method: "PUT",
          headers: {
            "Content-Type": "application/json",
            "Authorization": "Bearer " + adminToken
          },
          body: JSON.stringify(state)
        });
        if (res.status === 401) {
          adminToken = "";
          sessionStorage.removeItem("flow_admin_token");
          toast("Session expired. Please login again.");
        }
      } catch {
        toast("Network error saving to Cloudflare KV.");
      }
    }

    function saveCart() { updateCartBadge(); }

    function toast(msg) {
      const t = document.getElementById("toast");
      t.textContent = msg; t.classList.add("show");
      setTimeout(() => t.classList.remove("show"), 2600);
    }

    function fileToDataURL(file, maxW = 720, quality = 0.72) {
      return new Promise((res, rej) => {
        if (!file) return res(null);
        if (file.type && file.type.startsWith("video/")) {
          const r = new FileReader();
          r.onload = () => res(r.result);
          r.onerror = rej;
          r.readAsDataURL(file);
          return;
        }
        const r = new FileReader();
        r.onerror = rej;
        r.onload = () => {
          const img = new Image();
          img.onerror = () => res(r.result);
          img.onload = () => {
            let w = img.width, h = img.height;
            if (w > maxW) {
              h = Math.round((h * maxW) / w);
              w = maxW;
            }
            const canvas = document.createElement("canvas");
            canvas.width = w;
            canvas.height = h;
            const ctx = canvas.getContext("2d");
            ctx.drawImage(img, 0, 0, w, h);
            res(canvas.toDataURL("image/jpeg", quality));
          };
          img.src = r.result;
        };
        r.readAsDataURL(file);
      });
    }

    function generateReceiptImage(order) {
      const width = 620;
      const lineH = 26;
      const itemsCount = order.items.length;
      const height = 430 + itemsCount * lineH;
      const canvas = document.createElement("canvas");
      canvas.width = width;
      canvas.height = height;
      const ctx = canvas.getContext("2d");

      ctx.fillStyle = "#fdfcf9";
      ctx.fillRect(0, 0, width, height);
      ctx.fillStyle = "#ffffff";
      ctx.fillRect(24, 24, width - 48, height - 48);
      ctx.strokeStyle = "#e6e1d5";
      ctx.lineWidth = 2;
      ctx.strokeRect(24, 24, width - 48, height - 48);

      ctx.fillStyle = "#6d7f2a";
      ctx.fillRect(24, 24, width - 48, 86);
      ctx.fillStyle = "#ffffff";
      ctx.font = "bold 32px Georgia, serif";
      ctx.textAlign = "center";
      ctx.fillText("FLOW BAKES", width / 2, 66);
      ctx.font = "14px Inter, Arial, sans-serif";
      ctx.fillText("Official Order Receipt", width / 2, 92);

      let y = 144;
      ctx.textAlign = "left";
      ctx.fillStyle = "#1c1b18";
      ctx.font = "bold 15px Inter, Arial, sans-serif";
      ctx.fillText(`Order ID: ${order.id}`, 48, y); y += 22;
      ctx.font = "14px Inter, Arial, sans-serif";
      ctx.fillStyle = "#6b675e";
      ctx.fillText(`Date: ${new Date(order.date).toLocaleString()}`, 48, y); y += 28;

      ctx.strokeStyle = "#e6e1d5";
      ctx.beginPath(); ctx.moveTo(48, y); ctx.lineTo(width - 48, y); ctx.stroke(); y += 24;

      ctx.fillStyle = "#1c1b18";
      ctx.font = "bold 14px Inter, Arial, sans-serif";
      ctx.fillText("Customer Details", 48, y); y += 22;
      ctx.font = "14px Inter, Arial, sans-serif";
      ctx.fillText(`Name: ${order.customer.name}`, 48, y); y += 20;
      ctx.fillText(`Phone: ${order.customer.phone}`, 48, y); y += 20;
      ctx.fillText(`Province: ${order.customer.province} | District: ${order.customer.district}`, 48, y); y += 20;
      ctx.fillText(`City: ${order.customer.city}`, 48, y); y += 20;
      ctx.fillText(`Address: ${order.customer.address.slice(0, 68)}`, 48, y); y += 20;
      ctx.fillText(`Payment: ${order.paymentMethod}`, 48, y); y += 24;

      ctx.beginPath(); ctx.moveTo(48, y); ctx.lineTo(width - 48, y); ctx.stroke(); y += 24;

      ctx.font = "bold 14px Inter, Arial, sans-serif";
      ctx.fillText("Item", 48, y);
      ctx.textAlign = "right";
      ctx.fillText("Amount", width - 48, y);
      ctx.textAlign = "left";
      y += 24;

      ctx.font = "14px Inter, Arial, sans-serif";
      order.items.forEach(i => {
        const label = `${i.name}${i.weight ? ` (${i.weight})` : ""} x${i.qty}`;
        ctx.fillText(label.slice(0, 44), 48, y);
        ctx.textAlign = "right";
        ctx.fillText(`PKR ${i.price * i.qty}`, width - 48, y);
        ctx.textAlign = "left";
        y += lineH;
      });

      y += 6;
      ctx.beginPath(); ctx.moveTo(48, y); ctx.lineTo(width - 48, y); ctx.stroke(); y += 24;

      ctx.fillText("Subtotal:", 48, y);
      ctx.textAlign = "right";
      ctx.fillText(`PKR ${order.subtotal}`, width - 48, y);
      ctx.textAlign = "left";
      y += 22;

      ctx.fillText("Delivery:", 48, y);
      ctx.textAlign = "right";
      ctx.fillText(`PKR ${order.delivery}`, width - 48, y);
      ctx.textAlign = "left";
      y += 28;

      ctx.font = "bold 18px Inter, Arial, sans-serif";
      ctx.fillStyle = "#4f5e1d";
      ctx.fillText("TOTAL:", 48, y);
      ctx.textAlign = "right";
      ctx.fillText(`PKR ${order.total}`, width - 48, y);

      return canvas.toDataURL("image/jpeg", 0.85);
    }

    function downloadDataUrl(dataUrl, filename) {
      const a = document.createElement("a");
      a.href = dataUrl;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      a.remove();
    }

    function closeMobileMenu() { document.getElementById("navLinks").classList.remove("open"); }
    function closeModal(id) { document.getElementById(id).classList.remove("open"); }

    function socialSVG(platform) {
      const p = platform.toLowerCase();
      if (p.includes("whatsapp")) return `<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"/></svg>`;
      if (p.includes("instagram")) return `<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="2" width="20" height="20" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r="1"/></svg>`;
      if (p.includes("facebook")) return `<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"/></svg>`;
      if (p.includes("tiktok")) return `<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 12a4 4 0 1 0 4 4V4a5 5 0 0 0 5 5"/></svg>`;
      if (p.includes("youtube")) return `<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22.54 6.42a2.78 2.78 0 0 0-1.94-2C18.88 4 12 4 12 4s-6.88 0-8.6.46a2.78 2.78 0 0 0-1.94 2A29 29 0 0 0 1 11.75a29 29 0 0 0 .46 5.33A2.78 2.78 0 0 0 3.4 19c1.72.46 8.6.46 8.6.46s6.88 0 8.6-.46a2.78 2.78 0 0 0 1.94-2 29 29 0 0 0 .46-5.25 29 29 0 0 0-.46-5.33z"/><polygon points="9.75 15.02 15.5 11.75 9.75 8.48 9.75 15.02"/></svg>`;
      return `<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><line x1="2" y1="12" x2="22" y2="12"/><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/></svg>`;
    }

    function effectivePrice(p) {
      const catDisc = Number(state.categoryDiscounts[p.category] || 0);
      const prodDisc = Number(p.discount || 0);
      const disc = Math.max(catDisc, prodDisc);
      return { disc, final: Math.round(p.finalCost * (1 - disc / 100)) };
    }

    function renderAll() {
      document.getElementById("homeEyebrow").textContent = state.sections.homeEyebrow;
      document.getElementById("homeTitle").textContent = state.sections.homeTitle;
      document.getElementById("homeSubtitle").textContent = state.sections.homeSubtitle;
      document.getElementById("home").style.backgroundImage = `url('${state.sections.homeImage}')`;
      document.getElementById("productsTitle").textContent = state.sections.productsTitle;
      document.getElementById("productsSubtitle").textContent = state.sections.productsSubtitle;
      document.getElementById("dealsTitle").textContent = state.sections.dealsTitle;
      document.getElementById("dealsSubtitle").textContent = state.sections.dealsSubtitle;
      document.getElementById("contactTitle").textContent = state.sections.contactTitle;
      document.getElementById("contactSubtitle").textContent = state.sections.contactSubtitle;

      document.getElementById("contactEmail").textContent = state.contact.email;
      document.getElementById("contactPhone").textContent = state.contact.phone;
      document.getElementById("contactAddress").textContent = state.contact.address || "";
      document.getElementById("contactAddressWrap").style.display = state.contact.address ? "flex" : "none";

      const tabs = ["All", ...state.categories];
      document.getElementById("categoryTabs").innerHTML = tabs.map(c =>
        `<button class="tab-btn ${activeCat === c ? "active" : ""}" onclick="setCategory('${c}')">${c}</button>`
      ).join("");

      const list = activeCat === "All" ? state.products : state.products.filter(p => p.category === activeCat);
      document.getElementById("productsGrid").innerHTML = list.map(p => {
        const pr = effectivePrice(p);
        const w = p.weight || p.quantity || "";
        return `<article class="card">
          <div class="card-img-wrap">
            ${pr.disc > 0 ? `<span class="discount-pill">-${pr.disc}%</span>` : ""}
            <img src="${p.image}" alt="${p.name}" />
          </div>
          <div class="card-body">
            <span class="card-cat">${p.category}</span>
            <h3 class="card-title">${p.name}</h3>
            ${w ? `<span class="card-weight">${w}</span>` : ""}
            ${p.ingredients?.length ? `<p class="card-ing">${p.ingredients.join(", ")}</p>` : ""}
            <div class="price-row">
              <span class="price-now">PKR ${pr.final}</span>
              ${pr.disc > 0 ? `<span class="price-old">PKR ${p.finalCost}</span>` : ""}
            </div>
            <button class="btn btn-primary btn-sm" style="margin-top:8px;" onclick="addToCart('product','${p.id}')">Add to Cart</button>
          </div>
        </article>`;
      }).join("");

      const slSec = document.getElementById("sliderSection");
      if (state.sliderEnabled && state.slides.length) {
        slSec.style.display = "block";
        document.getElementById("sliderTrack").innerHTML = state.slides.map(s =>
          `<div class="slide">${s.type === "video" ? `<video src="${s.src}" controls muted playsinline loop autoplay></video>` : `<img src="${s.src}" alt="Showcase" />`}</div>`
        ).join("");
        document.getElementById("sliderDots").innerHTML = state.slides.map((_, i) =>
          `<button class="dot ${i === slideIdx ? "active" : ""}" onclick="goSlide(${i})"></button>`
        ).join("");
        document.getElementById("sliderTrack").style.transform = `translateX(-${slideIdx * 100}%)`;
      } else {
        slSec.style.display = "none";
      }

      document.getElementById("dealsGrid").innerHTML = state.deals.map(d =>
        `<article class="card">
          <div class="card-img-wrap"><img src="${d.image}" alt="${d.name}" /></div>
          <div class="card-body">
            <span class="card-cat">Deal</span>
            <h3 class="card-title">${d.name}</h3>
            <p class="card-ing">${d.desc || ""}</p>
            <div class="price-row"><span class="price-now">PKR ${d.price}</span></div>
            <button class="btn btn-primary btn-sm" style="margin-top:8px;" onclick="addToCart('deal','${d.id}')">Add Deal to Cart</button>
          </div>
        </article>`
      ).join("");

      document.getElementById("footerSocials").innerHTML = state.socials.map(so => {
        const isWa = so.name.toLowerCase().includes("whatsapp");
        const href = isWa ? `https://wa.me/${so.url.replace(/[^0-9]/g, "")}` : so.url;
        return `<a class="social-icon-link" href="${href}" target="_blank" rel="noopener" title="${so.name}">${socialSVG(so.name)}</a>`;
      }).join("");

      updateCartBadge();
      updateNotifBadge();
    }

    function setCategory(c) { activeCat = c; renderAll(); }
    function moveSlide(dir) { if (!state.slides.length) return; slideIdx = (slideIdx + dir + state.slides.length) % state.slides.length; renderAll(); }
    function goSlide(i) { slideIdx = i; renderAll(); }

    /* CONTACT FORM */
    async function submitContactMessage(e) {
      e.preventDefault();
      const msg = {
        id: "MSG-" + Date.now(),
        date: new Date().toISOString(),
        name: document.getElementById("msgName").value.trim(),
        email: document.getElementById("msgEmail").value.trim(),
        phone: document.getElementById("msgPhone").value.trim(),
        body: document.getElementById("msgBody").value.trim()
      };
      try {
        const res = await fetch(`${API_BASE}/api/messages`, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(msg)
        });
        if (!res.ok) return toast("Failed to send message.");
        state.messages.unshift(msg);
        e.target.reset();
        showDonePopup("Message Sent!", "Your message has been delivered to Flow Bakes. Our team will respond to your email shortly.");
      } catch {
        toast("Network error sending message.");
      }
    }

    /* CART & CHECKOUT */
    function updateCartBadge() { document.getElementById("cartBadge").textContent = cart.reduce((a, b) => a + b.qty, 0); }
    function addToCart(type, id) {
      const key = `${type}:${id}`;
      const existing = cart.find(i => i.key === key);
      if (existing) existing.qty += 1;
      else if (type === "product") {
        const p = state.products.find(x => x.id === id);
        cart.push({ key, type, id, name: p.name, weight: p.weight || p.quantity || "", price: effectivePrice(p).final, initCost: p.initCost, image: p.image, qty: 1, selected: true });
      } else {
        const d = state.deals.find(x => x.id === id);
        cart.push({ key, type, id, name: d.name, weight: "", price: Number(d.price), initCost: Math.round(d.price * 0.5), image: d.image, qty: 1, selected: true });
      }
      saveCart(); toast("Added to cart");
    }
    function openCart() { renderCartModal(); document.getElementById("cartModal").classList.add("open"); }
    function renderCartModal() {
      const wrap = document.getElementById("cartItemsList");
      if (!cart.length) {
        wrap.innerHTML = `<p style="color:var(--muted);">Your cart is empty.</p>`;
        document.getElementById("cartTotals").innerHTML = "";
        return;
      }
      wrap.innerHTML = cart.map((item, idx) =>
        `<div class="cart-item">
          <input type="checkbox" ${item.selected ? "checked" : ""} onchange="toggleCartItem(${idx})" />
          <img src="${item.image}" alt="${item.name}" />
          <div><strong>${item.name}</strong>${item.weight ? ` <span style="font-size:0.78rem;color:var(--muted);">(${item.weight})</span>` : ""}<div style="font-size:0.84rem;color:var(--muted);">PKR ${item.price} each</div></div>
          <div class="qty-ctrl">
            <button type="button" onclick="changeQty(${idx},-1)">-</button>
            <span>${item.qty}</span>
            <button type="button" onclick="changeQty(${idx},1)">+</button>
            <button type="button" onclick="removeCartItem(${idx})" style="color:var(--danger);">&times;</button>
          </div>
        </div>`
      ).join("");
      const selected = cart.filter(i => i.selected);
      const sub = selected.reduce((s, i) => s + i.price * i.qty, 0);
      const del = selected.length ? Number(state.deliveryCharge || 0) : 0;
      document.getElementById("cartTotals").innerHTML =
        `<div>Subtotal: <strong>PKR ${sub}</strong></div><div>Delivery: <strong>PKR ${del}</strong></div><div style="font-size:1.1rem;margin-top:4px;">Total: <strong>PKR ${sub + del}</strong></div>`;
      const sel = document.getElementById("custPayment");
      sel.innerHTML = `<option value="COD">Cash on Delivery (COD)</option>` +
        state.mobileAccounts.map((m, i) => `<option value="mobile:${i}">${m.name} (Mobile Account)</option>`).join("") +
        state.bankAccounts.map((b, i) => `<option value="bank:${i}">${b.name} (Bank Account)</option>`).join("");
      renderPaymentHint();
    }
    function toggleCartItem(idx) { cart[idx].selected = !cart[idx].selected; saveCart(); renderCartModal(); }
    function changeQty(idx, d) { cart[idx].qty = Math.max(1, cart[idx].qty + d); saveCart(); renderCartModal(); }
    function removeCartItem(idx) { cart.splice(idx, 1); saveCart(); renderCartModal(); }
    function renderPaymentHint() {
      const val = document.getElementById("custPayment").value;
      const box = document.getElementById("paymentHintBox");
      const ss = document.getElementById("screenshotField");
      const ssInput = document.getElementById("custScreenshot");
      if (val === "COD") { box.innerHTML = ""; ss.style.display = "none"; ssInput.required = false; }
      else {
        const [kind, idx] = val.split(":");
        const acc = kind === "mobile" ? state.mobileAccounts[idx] : state.bankAccounts[idx];
        box.innerHTML = `<div class="pay-info-box">Send payment to <strong>${acc.name}</strong>: <code>${kind === "mobile" ? acc.number : acc.id}</code></div>`;
        ss.style.display = "flex"; ssInput.required = true;
      }
    }

    /* ORDER SUBMISSION */
    async function placeOrder(e) {
      e.preventDefault();
      const selected = cart.filter(i => i.selected);
      if (!selected.length) return toast("Select at least 1 item to buy");
      const payVal = document.getElementById("custPayment").value;
      const isOnline = payVal !== "COD";
      const ssFile = document.getElementById("custScreenshot").files[0];
      if (isOnline && !ssFile) return toast("Payment screenshot is mandatory");
      const screenshot = isOnline ? await fileToDataURL(ssFile, 900, 0.72) : null;
      const sub = selected.reduce((s, i) => s + i.price * i.qty, 0);
      const initTotal = selected.reduce((s, i) => s + (i.initCost || 0) * i.qty, 0);
      const del = Number(state.deliveryCharge || 0);
      const order = {
        id: "ORD-" + Date.now(), date: new Date().toISOString(),
        customer: {
          name: document.getElementById("custName").value.trim(),
          phone: document.getElementById("custPhone").value.trim(),
          province: document.getElementById("custProvince").value,
          district: document.getElementById("custDistrict").value.trim(),
          city: document.getElementById("custCity").value.trim(),
          address: document.getElementById("custAddress").value.trim()
        },
        paymentMethod: payVal, screenshot, items: selected,
        initCost: initTotal, subtotal: sub, delivery: del, total: sub + del, status: "Received"
      };
      const receiptImage = generateReceiptImage(order);
      order.receiptImage = receiptImage;

      try {
        const res = await fetch(`${API_BASE}/api/orders`, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(order)
        });
        if (!res.ok) return toast("Failed to save order to Cloudflare DB.");
        state.orders.unshift(order);
        cart = cart.filter(i => !i.selected);
        saveCart();
        downloadDataUrl(receiptImage, `${order.id}-receipt.jpg`);
        e.target.reset();
        closeModal("cartModal");
        showDonePopup(
          "Order Confirmed!",
          `Thank you! Your order ${order.id} has been placed successfully. Your clean order receipt image has been downloaded.`
        );
      } catch {
        toast("Network error placing order.");
      }
    }

    /* ADMIN AUTH */
    function toggleAuthPw() {
      const inp = document.getElementById("authPass");
      const btn = document.getElementById("pwToggleBtn");
      const show = inp.type === "password";
      inp.type = show ? "text" : "password";
      btn.textContent = show ? "Hide" : "Show";
    }

    async function openAdmin() {
      if (adminToken) {
        await loadFromCloudflare();
        populateAdmin();
        document.getElementById("adminModal").classList.add("open");
        return;
      }
      try {
        const res = await fetch(`${API_BASE}/api/auth/status`);
        const data = await res.json();
        authMode = data.configured ? "login" : "setup";
      } catch {
        authMode = "login";
      }
      document.getElementById("authTitle").textContent =
        authMode === "setup" ? "One-Time Admin Setup" : "Admin Login";
      document.getElementById("authDesc").textContent =
        authMode === "setup"
          ? "Create your permanent Admin username & password. It will be saved directly to Cloudflare KV."
          : "Enter your Admin credentials stored in Cloudflare KV.";
      document.getElementById("authSubmitBtn").textContent =
        authMode === "setup" ? "Save Admin & Open Panel" : "Login";
      document.getElementById("authModal").classList.add("open");
    }

    async function submitAdminAuth(e) {
      e.preventDefault();
      const username = document.getElementById("authUser").value.trim();
      const password = document.getElementById("authPass").value;
      const endpoint = authMode === "setup" ? "/api/auth/setup" : "/api/auth/login";
      try {
        const res = await fetch(`${API_BASE}${endpoint}`, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ username, password })
        });
        const data = await res.json();
        if (!res.ok) return toast(data.error || "Authentication failed");
        adminToken = data.token;
        sessionStorage.setItem("flow_admin_token", adminToken);
        e.target.reset();
        closeModal("authModal");
        await loadFromCloudflare();
        populateAdmin();
        document.getElementById("adminModal").classList.add("open");
        toast(authMode === "setup" ? "Admin saved in Cloudflare KV!" : "Welcome back!");
      } catch {
        toast("Network error connecting to Cloudflare Worker.");
      }
    }

    async function logoutAdmin() {
      if (adminToken) {
        try {
          await fetch(`${API_BASE}/api/auth/logout`, {
            method: "POST",
            headers: { "Authorization": "Bearer " + adminToken }
          });
        } catch {}
      }
      adminToken = "";
      sessionStorage.removeItem("flow_admin_token");
      closeModal("adminModal");
      toast("Logged out");
    }

    /* ADMIN PANEL */
    function switchAdminTab(name, btn) {
      document.querySelectorAll(".admin-panel").forEach(p => p.classList.remove("active"));
      document.querySelectorAll(".admin-nav-btn").forEach(b => b.classList.remove("active"));
      document.getElementById("panel-" + name).classList.add("active");
      btn.classList.add("active");
      if (name === "invoice") renderInvoice(1);
    }

    function populateAdmin() {
      document.getElementById("edHomeTitle").value = state.sections.homeTitle;
      document.getElementById("edHomeEyebrow").value = state.sections.homeEyebrow;
      document.getElementById("edHomeSubtitle").value = state.sections.homeSubtitle;
      document.getElementById("edProductsTitle").value = state.sections.productsTitle;
      document.getElementById("edProductsSubtitle").value = state.sections.productsSubtitle;
      document.getElementById("edDealsTitle").value = state.sections.dealsTitle;
      document.getElementById("edDealsSubtitle").value = state.sections.dealsSubtitle;
      document.getElementById("edContactTitle").value = state.sections.contactTitle;
      document.getElementById("edContactSubtitle").value = state.sections.contactSubtitle;
      document.getElementById("catList").innerHTML = state.categories.map(c => `<option value="${c}">`).join("");
      const ingWrap = document.getElementById("newProdIngredients");
      if (!ingWrap.children.length) addIngredientInput("newProdIngredients");

      document.getElementById("adminProductsTable").innerHTML = state.products.map((p, idx) =>
        `<tr>
          <td><input value="${p.name}" onchange="updateProduct(${idx},'name',this.value)" style="width:130px;padding:6px;"/></td>
          <td><input value="${p.category}" onchange="updateProduct(${idx},'category',this.value)" style="width:90px;padding:6px;"/></td>
          <td><input type="number" value="${p.initCost}" onchange="updateProduct(${idx},'initCost',Number(this.value))" style="width:80px;padding:6px;"/></td>
          <td><input type="number" value="${p.finalCost}" onchange="updateProduct(${idx},'finalCost',Number(this.value))" style="width:80px;padding:6px;"/></td>
          <td><input type="number" value="${p.discount || 0}" onchange="updateProduct(${idx},'discount',Number(this.value))" style="width:65px;padding:6px;"/></td>
          <td><input type="text" value="${p.weight || p.quantity || ''}" placeholder="e.g. 500g" onchange="updateProduct(${idx},'weight',this.value.trim())" style="width:85px;padding:6px;"/></td>
          <td><button class="btn btn-danger btn-sm" onclick="deleteProduct(${idx})">Delete</button></td>
        </tr>`
      ).join("");

      document.getElementById("catDiscountList").innerHTML = state.categories.map(c =>
        `<div class="dyn-row"><strong style="width:120px;">${c}</strong><input type="number" min="0" max="100" data-cat-disc="${c}" value="${state.categoryDiscounts[c] || 0}" /><span>%</span></div>`
      ).join("");
      document.getElementById("edDeliveryCharge").value = state.deliveryCharge;

      document.getElementById("adminDealsList").innerHTML = state.deals.map((d, idx) =>
        `<div class="admin-card" style="display:flex;justify-content:space-between;align-items:center;">
          <div><strong>${d.name}</strong> — PKR ${d.price}<div style="font-size:0.82rem;color:var(--muted);">${d.desc || ""}</div></div>
          <button class="btn btn-danger btn-sm" onclick="deleteDeal(${idx})">Delete</button>
        </div>`
      ).join("");

      document.getElementById("sliderEnabledToggle").checked = state.sliderEnabled;
      document.getElementById("adminSlidesList").innerHTML = state.slides.map((s, idx) =>
        `<div class="admin-card" style="display:flex;justify-content:space-between;align-items:center;">
          <span>${s.type.toUpperCase()} Slide #${idx + 1}</span>
          <button class="btn btn-danger btn-sm" onclick="deleteSlide(${idx})">Delete</button>
        </div>`
      ).join("");

      renderAdminPayments();

      document.getElementById("adminSocialsList").innerHTML = state.socials.length ? state.socials.map((so, idx) =>
        `<div class="admin-card" style="display:flex;justify-content:space-between;align-items:center;">
          <div><strong>${so.name}</strong>: ${so.url}</div>
          <button class="btn btn-danger btn-sm" onclick="deleteSocial(${idx})">Delete</button>
        </div>`
      ).join("") : `<p style="color:var(--muted);">No social links added yet. Add one above to display its icon in the footer.</p>`;

      document.getElementById("edContactEmail").value = state.contact.email;
      document.getElementById("edContactPhone").value = state.contact.phone;
      document.getElementById("edContactAddress").value = state.contact.address || "";

      renderAdminOrders();
      renderAdminMessages();
    }

    function renderAdminMessages() {
      const wrap = document.getElementById("adminMessagesList");
      if (!state.messages.length) {
        wrap.innerHTML = `<p style="color:var(--muted);">No customer messages or complaints yet.</p>`;
        return;
      }
      wrap.innerHTML = state.messages.map((m, idx) => {
        const mailto = `mailto:${encodeURIComponent(m.email)}?subject=${encodeURIComponent("Reply from Flow Bakes — Re: " + m.id)}&body=${encodeURIComponent("Hi " + m.name + ",\n\nThank you for contacting Flow Bakes.\n\n")}`;
        return `<div class="admin-card">
          <div style="display:flex;justify-content:space-between;flex-wrap:wrap;gap:8px;">
            <div><strong>${m.name}</strong> (${m.email} | ${m.phone})</div>
            <span style="font-size:0.78rem;color:var(--muted);">${new Date(m.date).toLocaleString()}</span>
          </div>
          <p style="margin:10px 0;font-size:0.92rem;">${m.body}</p>
          <div style="display:flex;gap:8px;">
            <a class="btn btn-primary btn-sm" href="${mailto}">Reply via Email</a>
            <button class="btn btn-danger btn-sm" onclick="deleteMessage(${idx})">Delete</button>
          </div>
        </div>`;
      }).join("");
    }
    async function deleteMessage(idx) { state.messages.splice(idx, 1); await saveState(); renderAdminMessages(); }

    async function saveSections() {
      state.sections.homeTitle = document.getElementById("edHomeTitle").value;
      state.sections.homeEyebrow = document.getElementById("edHomeEyebrow").value;
      state.sections.homeSubtitle = document.getElementById("edHomeSubtitle").value;
      state.sections.productsTitle = document.getElementById("edProductsTitle").value;
      state.sections.productsSubtitle = document.getElementById("edProductsSubtitle").value;
      state.sections.dealsTitle = document.getElementById("edDealsTitle").value;
      state.sections.dealsSubtitle = document.getElementById("edDealsSubtitle").value;
      state.sections.contactTitle = document.getElementById("edContactTitle").value;
      state.sections.contactSubtitle = document.getElementById("edContactSubtitle").value;
      const hi = await fileToDataURL(document.getElementById("edHomeImg").files[0], 1280, 0.78);
      if (hi) state.sections.homeImage = hi;
      await saveState(); toast("Sections saved to Cloudflare DB");
    }

    function addIngredientInput(containerId) {
      const div = document.createElement("div");
      div.className = "dyn-row";
      div.innerHTML = `<input placeholder="Ingredient..." /><button type="button" class="btn btn-outline btn-sm" onclick="this.parentElement.remove()">&times;</button>`;
      document.getElementById(containerId).appendChild(div);
    }
    async function addCategory() {
      const v = document.getElementById("newCatInput").value.trim();
      if (!v) return;
      if (!state.categories.includes(v)) { state.categories.push(v); state.categoryDiscounts[v] = 0; await saveState(); populateAdmin(); toast("Category saved"); }
      document.getElementById("newCatInput").value = "";
    }
    async function publishProduct() {
      const name = document.getElementById("newProdName").value.trim();
      const category = document.getElementById("newProdCat").value.trim();
      const initCost = Number(document.getElementById("newProdInit").value || 0);
      const finalCost = Number(document.getElementById("newProdFinal").value || 0);
      const weight = document.getElementById("newProdQty").value.trim();
      if (!name || !category || !finalCost) return toast("Fill required product fields");
      if (!state.categories.includes(category)) { state.categories.push(category); state.categoryDiscounts[category] = 0; }
      const ingredients = [...document.querySelectorAll("#newProdIngredients input")].map(i => i.value.trim()).filter(Boolean);
      const imgFile = document.getElementById("newProdImg").files[0];
      const image = (await fileToDataURL(imgFile, 700, 0.7)) || "https://images.unsplash.com/photo-1578985545062-69928b1d9587?auto=format&fit=crop&w=800&q=80";
      state.products.push({ id: "p" + Date.now(), name, category, initCost, finalCost, discount: 0, weight, ingredients, image });
      await saveState();
      populateAdmin();
      toast("Product saved to Cloudflare DB");
      document.getElementById("newProdName").value = "";
      document.getElementById("newProdInit").value = "";
      document.getElementById("newProdFinal").value = "";
      document.getElementById("newProdQty").value = "";
      document.getElementById("newProdImg").value = "";
      document.getElementById("newProdIngredients").innerHTML = "";
      addIngredientInput("newProdIngredients");
    }
    async function updateProduct(idx, field, val) { state.products[idx][field] = val; await saveState(); toast("Product updated"); }
    async function deleteProduct(idx) { state.products.splice(idx, 1); await saveState(); populateAdmin(); }

    async function saveDiscounts() {
      document.querySelectorAll("[data-cat-disc]").forEach(el => { state.categoryDiscounts[el.dataset.catDisc] = Number(el.value || 0); });
      state.deliveryCharge = Number(document.getElementById("edDeliveryCharge").value || 0);
      await saveState(); toast("Discounts & delivery saved");
    }

    async function addDeal() {
      const name = document.getElementById("newDealName").value.trim();
      const price = Number(document.getElementById("newDealPrice").value || 0);
      const desc = document.getElementById("newDealDesc").value.trim();
      if (!name || !price) return toast("Enter deal name and price");
      const image = (await fileToDataURL(document.getElementById("newDealImg").files[0], 700, 0.7)) || "https://images.unsplash.com/photo-1486427944299-d1955d23e34d?auto=format&fit=crop&w=800&q=80";
      state.deals.push({ id: "d" + Date.now(), name, price, desc, image });
      await saveState(); populateAdmin(); toast("Deal saved to Cloudflare DB");
      document.getElementById("newDealName").value = "";
      document.getElementById("newDealPrice").value = "";
      document.getElementById("newDealDesc").value = "";
      document.getElementById("newDealImg").value = "";
    }
    async function deleteDeal(idx) {
      if (state.deals.length <= 1) return toast("Minimum 1 deal is required");
      state.deals.splice(idx, 1); await saveState(); populateAdmin();
    }

    async function toggleSliderEnabled() { state.sliderEnabled = document.getElementById("sliderEnabledToggle").checked; await saveState(); }
    async function addSlide() {
      const type = document.getElementById("newSlideType").value;
      const url = document.getElementById("newSlideUrl").value.trim();
      const file = document.getElementById("newSlideFile").files[0];
      const src = file ? await fileToDataURL(file, 1000, 0.72) : url;
      if (!src) return toast("Select a file or paste a URL");
      state.slides.push({ id: "s" + Date.now(), type, src });
      await saveState(); populateAdmin(); toast("Slide saved");
      document.getElementById("newSlideUrl").value = "";
      document.getElementById("newSlideFile").value = "";
    }
    async function deleteSlide(idx) {
      if (state.slides.length <= 1) return toast("Minimum 1 slide is required");
      state.slides.splice(idx, 1); slideIdx = 0; await saveState(); populateAdmin();
    }

    function renderAdminOrders() {
      const q = (document.getElementById("orderSearchPhone").value || "").trim();
      const filtered = q ? state.orders.filter(o => o.customer.phone.includes(q)) : state.orders;
      document.getElementById("adminOrdersList").innerHTML = filtered.length ? filtered.map(o => {
        const receiptSrc = o.receiptImage || generateReceiptImage(o);
        return `<div class="admin-card">
          <div style="display:flex;justify-content:space-between;flex-wrap:wrap;gap:8px;align-items:center;">
            <div><strong>${o.id}</strong> — ${o.customer.name} (${o.customer.phone})</div>
            <select onchange="updateOrderStatus('${o.id}',this.value)" style="padding:5px 10px;border-radius:8px;border:1px solid var(--border);font-weight:600;">
              <option value="Received" ${o.status === "Received" ? "selected" : ""}>Received</option>
              <option value="Delivered" ${o.status === "Delivered" ? "selected" : ""}>Delivered</option>
            </select>
          </div>
          <div style="font-size:0.84rem;color:var(--muted);margin:6px 0;">
            ${o.customer.address}, ${o.customer.city}, ${o.customer.district}, ${o.customer.province} | Payment: ${o.paymentMethod} | Total: PKR ${o.total}
          </div>
          <div class="order-docs-grid">
            <div class="order-doc-card">
              <strong style="font-size:0.84rem;">Order Receipt (No Screenshot)</strong>
              <img src="${receiptSrc}" alt="Receipt" />
              <div class="order-doc-actions">
                <button class="btn btn-outline btn-sm" onclick="previewOrderDoc('${o.id}','receipt')">Preview</button>
                <button class="btn btn-primary btn-sm" onclick="downloadOrderDoc('${o.id}','receipt')">Download</button>
              </div>
            </div>
            ${o.screenshot ? `
            <div class="order-doc-card">
              <strong style="font-size:0.84rem;">Payment Screenshot</strong>
              <img src="${o.screenshot}" alt="Payment Screenshot" />
              <div class="order-doc-actions">
                <button class="btn btn-outline btn-sm" onclick="previewOrderDoc('${o.id}','screenshot')">Preview</button>
                <button class="btn btn-primary btn-sm" onclick="downloadOrderDoc('${o.id}','screenshot')">Download</button>
              </div>
            </div>` : ""}
          </div>
        </div>`;
      }).join("") : `<p style="color:var(--muted);">No orders found.</p>`;
    }

    function previewOrderDoc(orderId, kind) {
      const o = state.orders.find(x => x.id === orderId);
      if (!o) return;
      if (kind === "receipt") {
        const src = o.receiptImage || generateReceiptImage(o);
        openImagePreview(src, `Receipt — ${o.id}`, `${o.id}-receipt.jpg`);
      } else if (o.screenshot) {
        openImagePreview(o.screenshot, `Payment Screenshot — ${o.id}`, `${o.id}-payment-screenshot.jpg`);
      }
    }

    function downloadOrderDoc(orderId, kind) {
      const o = state.orders.find(x => x.id === orderId);
      if (!o) return;
      if (kind === "receipt") {
        const src = o.receiptImage || generateReceiptImage(o);
        downloadDataUrl(src, `${o.id}-receipt.jpg`);
      } else if (o.screenshot) {
        downloadDataUrl(o.screenshot, `${o.id}-payment-screenshot.jpg`);
      }
    }

    async function updateOrderStatus(id, status) {
      const o = state.orders.find(x => x.id === id);
      if (!o) return;
      o.status = status;
      if (!Array.isArray(state.notifications)) state.notifications = [];
      const notifMsg = status === "Received"
        ? `Order ${o.id} is received and will be delivered in 2 days. We will notify you.`
        : `Order ${o.id} is delivered. Thank you for choosing Flow Bakes!`;
      state.notifications.unshift({
        id: "NTF-" + Date.now(),
        orderId: o.id,
        title: `Order ${status} — ${o.id}`,
        message: notifMsg,
        date: new Date().toISOString()
      });
      await saveState();
      toast(`Status updated to ${status} & customer notified`);
    }

    function parseDDMMYYYY(s) { const p = s.split("-"); return p.length === 3 ? new Date(`${p[2]}-${p[1]}-${p[0]}`) : null; }
    function renderInvoice(months) {
      const now = new Date();
      let from, to = now;
      if (months > 0) { from = new Date(now); from.setMonth(now.getMonth() - months); }
      else { from = parseDDMMYYYY(document.getElementById("invFrom").value) || new Date(0); to = parseDDMMYYYY(document.getElementById("invTo").value) || now; }
      const list = state.orders.filter(o => { const d = new Date(o.date); return d >= from && d <= to; });
      const initCost = list.reduce((s, o) => s + (o.initCost || 0), 0);
      const finalCost = list.reduce((s, o) => s + (o.subtotal || 0), 0);
      const profit = finalCost - initCost;
      const received = list.filter(o => o.status === "Received").length;
      const delivered = list.filter(o => o.status === "Delivered").length;
      document.getElementById("invoiceStats").innerHTML = `
        <div class="stat-box"><div class="stat-label">Initial Cost</div><div class="stat-val">PKR ${initCost}</div></div>
        <div class="stat-box"><div class="stat-label">Orders Received</div><div class="stat-val">${received}</div></div>
        <div class="stat-box"><div class="stat-label">Orders Delivered</div><div class="stat-val">${delivered}</div></div>
        <div class="stat-box"><div class="stat-label">Final Cost (Sales)</div><div class="stat-val">PKR ${finalCost}</div></div>
        <div class="stat-box"><div class="stat-label">Profit</div><div class="stat-val">PKR ${profit}</div></div>
      `;
      const c = document.getElementById("profitChart"), ctx = c.getContext("2d");
      ctx.clearRect(0, 0, c.width, c.height);
      const labels = ["Init Cost", "Sales", "Profit", "Received", "Delivered"];
      const vals = [initCost, finalCost, Math.max(0, profit), received * 100, delivered * 100];
      const maxVal = Math.max(...vals, 100);
      labels.forEach((lbl, i) => {
        const h = (vals[i] / maxVal) * 150, x = 90 + i * 130;
        ctx.fillStyle = i === 2 ? "#6d7f2a" : i === 1 ? "#c69f4c" : "#8b8579";
        ctx.fillRect(x, 215 - h, 70, h);
        ctx.fillStyle = "#1c1b18"; ctx.font = "13px Inter, sans-serif"; ctx.textAlign = "center";
        ctx.fillText(lbl, x + 35, 237);
      });
    }

    function renderAdminPayments() {
      document.getElementById("mobileAccountsList").innerHTML = state.mobileAccounts.map((m, i) =>
        `<div class="dyn-row"><input value="${m.name}" onchange="state.mobileAccounts[${i}].name=this.value" placeholder="Account Name" /><input value="${m.number}" onchange="state.mobileAccounts[${i}].number=this.value" placeholder="Phone Number" /><button class="btn btn-danger btn-sm" onclick="removePaymentAccount('mobile',${i})">&times;</button></div>`
      ).join("");
      document.getElementById("bankAccountsList").innerHTML = state.bankAccounts.map((b, i) =>
        `<div class="dyn-row"><input value="${b.name}" onchange="state.bankAccounts[${i}].name=this.value" placeholder="Bank / Account Name" /><input value="${b.id}" onchange="state.bankAccounts[${i}].id=this.value" placeholder="IBAN / Account ID" /><button class="btn btn-danger btn-sm" onclick="removePaymentAccount('bank',${i})">&times;</button></div>`
      ).join("");
    }
    function addPaymentAccount(kind) {
      const arr = kind === "mobile" ? state.mobileAccounts : state.bankAccounts;
      if (arr.length >= 2) return toast("Maximum 2 accounts allowed");
      arr.push(kind === "mobile" ? { name: "", number: "" } : { name: "", id: "" });
      renderAdminPayments();
    }
    function removePaymentAccount(kind, i) {
      const arr = kind === "mobile" ? state.mobileAccounts : state.bankAccounts;
      if (arr.length <= 1) return toast("Minimum 1 account required");
      arr.splice(i, 1); renderAdminPayments();
    }
    async function savePaymentAccounts() { await saveState(); toast("Payment methods saved"); }

    async function addSocial() {
      const name = document.getElementById("newSocialName").value.trim();
      const url = document.getElementById("newSocialUrl").value.trim();
      if (!name || !url) return toast("Enter platform name and URL/number");
      state.socials.push({ id: "so" + Date.now(), name, url });
      await saveState(); populateAdmin(); toast("Social icon added to footer");
      document.getElementById("newSocialName").value = "";
      document.getElementById("newSocialUrl").value = "";
    }
    async function deleteSocial(idx) { state.socials.splice(idx, 1); await saveState(); populateAdmin(); }

    async function saveContact() {
      state.contact.email = document.getElementById("edContactEmail").value.trim();
      state.contact.phone = document.getElementById("edContactPhone").value.trim();
      state.contact.address = document.getElementById("edContactAddress").value.trim();
      await saveState(); toast("Contact saved");
    }

    renderAll();
    loadFromCloudflare();
  </script>
</body>
</html>
