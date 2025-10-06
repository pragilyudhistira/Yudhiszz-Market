# Yudhiszz-Market
mapel pilihan 
<!doctype html>

<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Yudhiszz Market — Shop</title>
  <style>
    :root{--accent:#2A6049;--bg:#f7f7f7;--card:#fff;--muted:#666}
    *{box-sizing:border-box}
    body{font-family:system-ui,-apple-system,Segoe UI,Roboto,'Helvetica Neue',Arial;margin:0;background:var(--bg);color:#111}
    header{background:linear-gradient(90deg,var(--accent),#19603f);color:#fff;padding:24px}
    .container{max-width:1100px;margin:0 auto;padding:20px}
    .brand{display:flex;align-items:center;gap:16px}
    .brand h1{margin:0;font-size:28px}
    nav{margin-top:12px}
    nav a{color:rgba(255,255,255,0.9);text-decoration:none;margin-right:12px}
    .hero{background:white;border-radius:12px;padding:28px;margin-top:18px;display:flex;gap:20px;align-items:center}
    .hero .left{flex:1}
    .hero h2{margin:0 0 8px 0}
    .btn{display:inline-block;padding:10px 14px;border-radius:8px;background:var(--accent);color:#fff;text-decoration:none}.section{margin-top:28px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:18px}
.card{background:var(--card);padding:12px;border-radius:10px;box-shadow:0 6px 18px rgba(16,24,40,0.06);text-align:center}
.card img{width:100%;height:140px;object-fit:cover;border-radius:8px}
.price{font-weight:700;margin-top:8px}
.muted{color:var(--muted);font-size:14px}

footer{margin-top:40px;padding:28px 0;color:var(--muted)}
.footer-grid{display:flex;flex-wrap:wrap;gap:24px}
.col{min-width:200px}

@media(max-width:640px){.hero{flex-direction:column}}

  </style>
</head>
<body>
  <header>
    <div class="container">
      <div class="brand">
        <div style="width:56px;height:56px;background:#fff;border-radius:8px;display:flex;align-items:center;justify-content:center;color:var(--accent);font-weight:700">YM</div>
        <div>
          <h1>Yudhiszz Market</h1>
          <div class="muted">WE'LL DELIVER EVERYTHING YOU NEED</div>
        </div>
      </div>
      <nav>
        <a href="#home">Home</a>
        <a href="#shop">Shop</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>  <main class="container">
    <section class="hero">
      <div class="left">
        <h2>Shop Online — Weekly Deals</h2>
        <p class="muted">I'm a paragraph. Click here to add your own text and edit me.</p>
        <a class="btn" href="#shop">SHOP ONLINE</a>
      </div>
      <div style="width:300px;text-align:center">
        <img src="https://via.placeholder.com/300x180?text=Yudhiszz+Market" alt="Yudhiszz Market" style="width:100%;border-radius:8px;">
      </div>
    </section><section id="shop" class="section">
  <h3>Weekly Deals</h3>
  <div class="grid">
    <!-- Using content from the Wix site: product placeholders and prices -->
    <div class="card">
      <img src="https://via.placeholder.com/400x300?text=Product+1" alt="Product 1">
      <div class="muted">Special Price</div>
      <div class="price">I'm a product — Regular Price Rp9.99 <br> <small style="color:var(--muted);font-weight:600">Sale Price Rp8.99</small></div>
      <button style="margin-top:8px;padding:8px 12px;border-radius:8px;border:0;background:var(--accent);color:#fff">Add to Cart</button>
    </div>

    <div class="card">
      <img src="https://via.placeholder.com/400x300?text=Product+2" alt="Product 2">
      <div class="muted">Special Price</div>
      <div class="price">I'm a product — Regular Price Rp9.99 <br> <small style="color:var(--muted);font-weight:600">Sale Price Rp8.99</small></div>
      <button style="margin-top:8px;padding:8px 12px;border-radius:8px;border:0;background:var(--accent);color:#fff">Add to Cart</button>
    </div>

    <div class="card">
      <img src="https://via.placeholder.com/400x300?text=Product+3" alt="Product 3">
      <div class="muted">Special Price</div>
      <div class="price">I'm a product — Regular Price Rp9.99 <br> <small style="color:var(--muted);font-weight:600">Sale Price Rp8.99</small></div>
      <button style="margin-top:8px;padding:8px 12px;border-radius:8px;border:0;background:var(--accent);color:#fff">Add to Cart</button>
    </div>

    <div class="card">
      <img src="https://via.placeholder.com/400x300?text=Product+4" alt="Product 4">
      <div class="muted">Special Price</div>
      <div class="price">I'm a product — Regular Price Rp9.99 <br> <small style="color:var(--muted);font-weight:600">Sale Price Rp8.99</small></div>
      <button style="margin-top:8px;padding:8px 12px;border-radius:8px;border:0;background:var(--accent);color:#fff">Add to Cart</button>
    </div>

    <div class="card">
      <img src="https://via.placeholder.com/400x300?text=Product+5" alt="Product 5">
      <div class="muted">Special Price</div>
      <div class="price">I'm a product — Regular Price Rp9.99 <br> <small style="color:var(--muted);font-weight:600">Sale Price Rp8.99</small></div>
      <button style="margin-top:8px;padding:8px 12px;border-radius:8px;border:0;background:var(--accent);color:#fff">Add to Cart</button>
    </div>

    <div class="card">
      <img src="https://via.placeholder.com/400x300?text=Product+6" alt="Product 6">
      <div class="muted">Special Price</div>
      <div class="price">I'm a product — Regular Price Rp9.99 <br> <small style="color:var(--muted);font-weight:600">Sale Price Rp8.99</small></div>
      <button style="margin-top:8px;padding:8px 12px;border-radius:8px;border:0;background:var(--accent);color:#fff">Add to Cart</button>
    </div>
  </div>
</section>

<section class="section">
  <h3>Grab 'N Go</h3>
  <p class="muted">I'm a paragraph. Click here to add your own text and edit me.</p>
  <div class="grid">
    <div class="card">
      <img src="https://via.placeholder.com/400x300?text=Grab+1" alt="Grab 1">
      <div class="price">I'm a product — Price Rp9.99</div>
      <button style="margin-top:8px;padding:8px 12px;border-radius:8px;border:0;background:var(--accent);color:#fff">Add to Cart</button>
    </div>
    <div class="card">
      <img src="https://via.placeholder.com/400x300?text=Grab+2" alt="Grab 2">
      <div class="price">I'm a product — Price Rp9.99</div>
      <button style="margin-top:8px;padding:8px 12px;border-radius:8px;border:0;background:var(--accent);color:#fff">Add to Cart</button>
    </div>
    <div class="card">
      <img src="https://via.placeholder.com/400x300?text=Grab+3" alt="Grab 3">
      <div class="price">I'm a product — Price Rp9.99</div>
      <button style="margin-top:8px;padding:8px 12px;border-radius:8px;border:0;background:var(--accent);color:#fff">Add to Cart</button>
    </div>
  </div>
</section>

<section class="section">
  <h3>Store Info</h3>
  <div style="display:flex;gap:24px;flex-wrap:wrap;align-items:flex-start">
    <div class="card col" style="flex:1;min-width:260px;text-align:left">
      <h4>Address</h4>
      <p class="muted">Jl. Mayjend Kalimanah Purbalingga</p>

      <h4 style="margin-top:12px">Opening Hours</h4>
      <p class="muted">Mon - Fri: 7am - 10pm<br>Saturday: 8am - 10pm<br>Sunday: 8am - 11pm</p>
    </div>

    <div class="card col" style="min-width:260px">
      <h4>Policies</h4>
      <p class="muted">Shipping & Returns • Store Policy • FAQ</p>

      <h4 style="margin-top:12px">Contact</h4>
      <p class="muted">Email: <a href="mailto:info@yudhiszz.example">info@yudhiszz.example</a><br>Social: YouTube • Instagram • Facebook</p>
    </div>
  </div>
</section>

<footer>
  <div class="container">
    <div class="footer-grid">
      <div>© 2025 by Yudhiszz Market.</div>
      <div class="muted">GET IT FRESH — Subscribe to our newsletter</div>
    </div>
  </div>
</footer>

  </main></body>
</html>
