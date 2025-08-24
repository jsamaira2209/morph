# morph
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Morph – Morph Your Movement</title>
  <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
  <style>
    body { margin:0; font-family: 'Roboto', sans-serif; background-color:#f5f5f5; color:#222; }
    header { background-color:#000; color:#fff; padding:20px; text-align:center; position:sticky; top:0; z-index:1000; }
    header h1 { margin:0; font-size:2.5em; }
    nav { margin-top:10px; }
    nav a { color:#fff; text-decoration:none; margin:0 15px; font-weight:500; }
    nav a:hover { text-decoration:underline; }
    section { padding:60px 20px; max-width:1200px; margin:auto; }
    .hero { background:url('https://source.unsplash.com/1600x600/?nature,art') center/cover no-repeat; color:#fff; text-align:center; padding:120px 20px; }
    .hero h2 { font-size:3em; margin:0 0 20px; }
    .hero p { font-size:1.2em; }
    .button { display:inline-block; margin-top:20px; padding:15px 30px; background-color:#222; color:#fff; text-decoration:none; font-weight:bold; border-radius:5px; transition:0.3s; }
    .button:hover { background-color:#444; }
    .products { display:grid; grid-template-columns:repeat(auto-fit, minmax(250px, 1fr)); gap:30px; }
    .product-card { background:#fff; padding:20px; border-radius:10px; text-align:center; box-shadow:0 4px 8px rgba(0,0,0,0.1); }
    .product-card img { width:100%; height:250px; object-fit:cover; border-radius:10px; }
    footer { background-color:#000; color:#fff; text-align:center; padding:40px 20px; }
    footer a { color:#fff; text-decoration:underline; }
    form input, form textarea { width:100%; padding:10px; margin-bottom:15px; border-radius:5px; border:1px solid #ccc; font-family:'Roboto', sans-serif; font-size:1em; }
    form button { padding:12px 25px; background-color:#222; color:#fff; border:none; border-radius:5px; font-weight:bold; cursor:pointer; transition:0.3s; }
    form button:hover { background-color:#444; }
    .instagram-feed { display:grid; grid-template-columns:repeat(auto-fit, minmax(150px, 1fr)); gap:15px; margin-top:30px; }
    .instagram-feed img { width:100%; border-radius:10px; }
    .donation-tracker { background:#222; color:#fff; text-align:center; padding:40px 20px; border-radius:10px; margin:40px 0; }
    .donation-tracker h3 { margin-bottom:20px; }
    .tracker-item { font-size:1.2em; margin:10px 0; }
  </style>
</head>
<body>

<header>
  <h1>Morph</h1>
  <nav>
    <a href="#home">Home</a>
    <a href="#shop">Shop</a>
    <a href="#about">About</a>
    <a href="#causes">Causes</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<section id="home" class="hero">
  <h2>Morph Your Movement</h2>
  <p>Wear transformation. Support causes. Make a statement.</p>
  <a href="#shop" class="button">Shop the Collection</a>
</section>

<section id="shop">
  <h2 style="text-align:center;">Shop</h2>
  <div class="products">
    <div class="product-card">
      <img src="https://source.unsplash.com/400x400/?tshirt" alt="Product 1">
      <h3>Forest Hoodie</h3>
      <p>Part of the Nature Fusion Series – supports reforestation.</p>
      <a href="#" class="button">Buy Now</a>
    </div>
    <div class="product-card">
      <img src="https://source.unsplash.com/400x400/?tote" alt="Product 2">
      <h3>Eco Tote Bag</h3>
      <p>Carry your style and support environmental causes.</p>
      <a href="#" class="button">Buy Now</a>
    </div>
    <div class="product-card">
      <img src="https://source.unsplash.com/400x400/?poster" alt="Product 3">
      <h3>Art Print Poster</h3>
      <p>Decorate your space and support social impact.</p>
      <a href="#" class="button">Buy Now</a>
    </div>
  </div>
</section>

<section id="about">
  <h2 style="text-align:center;">About Morph</h2>
  <p style="max-width:800px;margin:auto;text-align:center;">
    Morph is a youth-driven fashion brand merging creativity, activism, and wearable design. Each product supports a cause and carries a story. We believe fashion can do more than look good—it can make an impact.
  </p>
</section>

<section id="causes">
  <h2 style="text-align:center;">Causes</h2>
  <p style="max-width:800px;margin:auto;text-align:center;">
    Each collection supports a social or environmental issue. Our first series, <strong>The Nature Fusion Series</strong>, highlights forests and the importance of conservation. Future drops will address oceans, air, wildlife, and more.
  </p>

  <!-- Donation Tracker -->
  <div class="donation-tracker">
    <h3>Impact Tracker</h3>
    <div class="tracker-item">🌱 120 Trees Planted</div>
    <div class="tracker-item">💧 50 Liters of Water Saved</div>
    <div class="tracker-item">🧠 20 Youth Counseling Sessions Funded</div>
  </div>
</section>

<!-- Instagram Feed -->
<section id="instagram">
  <h2 style="text-align:center;">Instagram Feed</h2>
  <div class="instagram-feed">
    <img src="https://source.unsplash.com/200x200/?fashion" alt="IG Post 1">
    <img src="https://source.unsplash.com/200x200/?clothing" alt="IG Post 2">
    <img src="https://source.unsplash.com/200x200/?art" alt="IG Post 3">
    <img src="https://source.unsplash.com/200x200/?activism" alt="IG Post 4">
    <img src="https://source.unsplash.com/200x200/?nature" alt="IG Post 5">
    <img src="https://source.unsplash.com/200x200/?design" alt="IG Post 6">
  </div>
</section>

<section id="contact">
  <h2 style="text-align:center;">Contact</h2>
  <form style="max-width:600px;margin:auto;">
    <input type="text" placeholder="Your Name" required>
    <input type="email" placeholder="Your Email" required>
    <textarea rows="5" placeholder="Your Message"></textarea>
    <button type="submit">Send Message</button>
  </form>
</section>

<footer>
  <p>&copy; 2025 Morph. <a href="#home">Back to top</a></p>
</footer>

</body>
</html>
