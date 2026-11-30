<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DIAT 2.0 | Breathe Better. Live Smarter.</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, Helvetica, sans-serif;
}

body {
  background: #f7faf9;
  color: #183b35;
}

/* NAVBAR */
header {
  background: white;
  padding: 18px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: sticky;
  top: 0;
  z-index: 100;
  box-shadow: 0 2px 15px #00000008;
}

.logo {
  font-size: 27px;
  font-weight: 900;
  color: #137d70;
  letter-spacing: 2px;
}

nav a {
  text-decoration: none;
  color: #344d48;
  margin: 0 15px;
  font-size: 14px;
}

.actions {
  display: flex;
  align-items: center;
  gap: 18px;
}

.search {
  padding: 10px 15px;
  border: 1px solid #dce8e4;
  border-radius: 25px;
  background: #f7faf9;
  outline: none;
}

/* HERO */
.hero {
  margin: 30px 5%;
  border-radius: 28px;
  min-height: 440px;
  padding: 65px;
  display: flex;
  align-items: center;
  background:
    linear-gradient(90deg, #e9f7f3 0%, #e9f7f3 45%, #d6eee7 100%);
  overflow: hidden;
}

.hero-content {
  width: 50%;
}

.hero h1 {
  font-size: 54px;
  line-height: 1.1;
  margin: 20px 0;
}

.hero h1 span {
  color: #168b7a;
}

.hero p {
  color: #5c7770;
  font-size: 17px;
  line-height: 1.8;
  max-width: 440px;
}

.tag {
  display: inline-block;
  background: #d5eee6;
  color: #207b6b;
  padding: 9px 15px;
  border-radius: 30px;
  font-size: 12px;
  font-weight: bold;
}

.btn {
  display: inline-block;
  padding: 14px 24px;
  background: #157c70;
  color: white;
  text-decoration: none;
  border-radius: 10px;
  margin-top: 25px;
  font-weight: bold;
  border: none;
  cursor: pointer;
}

.btn:hover {
  background: #0e6259;
}

.hero-image {
  width: 50%;
  text-align: center;
}

.hero-image img {
  width: 100%;
  max-width: 500px;
  border-radius: 25px;
}

/* CATEGORIES */
.section {
  padding: 35px 7%;
}

.section-title {
  font-size: 27px;
  margin-bottom: 25px;
}

.categories {
  display: grid;
  grid-template-columns: repeat(6, 1fr);
  gap: 18px;
}

.category {
  background: white;
  padding: 25px 15px;
  border-radius: 18px;
  text-align: center;
  transition: .3s;
  cursor: pointer;
  border: 1px solid #edf2f0;
}

.category:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px #00000008;
}

.category .emoji {
  font-size: 32px;
  margin-bottom: 12px;
}

/* PROMO CARDS */
.promos {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 22px;
  margin-top: 25px;
}

.promo {
  padding: 35px;
  border-radius: 22px;
  min-height: 210px;
}

.promo:first-child {
  background: #e4f3ed;
}

.promo:last-child {
  background: #173f37;
  color: white;
}

.promo h2 {
  margin-bottom: 12px;
}

.promo p {
  line-height: 1.7;
  opacity: .8;
}

/* SERVICES */
.services {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
  background: white;
  padding: 30px;
  border-radius: 20px;
}

.service {
  text-align: center;
}

.service .emoji {
  font-size: 27px;
  margin-bottom: 10px;
}

.service p {
  color: #80918b;
  font-size: 13px;
  margin-top: 7px;
}

/* PRODUCTS */
.products {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 22px;
}

.product {
  background: white;
  border: 1px solid #edf1ef;
  border-radius: 20px;
  overflow: hidden;
  transition: .3s;
}

.product:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 30px #00000008;
}

.product img {
  width: 100%;
  height: 220px;
  object-fit: contain;
  background: #f6f9f8;
  padding: 20px;
}

.product-info {
  padding: 20px;
}

.product-info h3 {
  font-size: 17px;
  margin-bottom: 10px;
}

.price {
  font-size: 20px;
  font-weight: bold;
  margin: 12px 0;
}

.old-price {
  font-size: 13px;
  color: #9aa7a2;
  text-decoration: line-through;
  margin-left: 7px;
}

.product-info button {
  width: 100%;
  padding: 12px;
  border: none;
  background: #167e70;
  color: white;
  border-radius: 9px;
  cursor: pointer;
}

/* MISSION */
.mission {
  margin: 40px 7%;
  background: #173e36;
  color: white;
  padding: 55px;
  border-radius: 25px;
}

.mission p {
  max-width: 650px;
  line-height: 1.8;
  color: #c9dfd7;
  margin-top: 15px;
}

/* FOOTER */
footer {
  background: white;
  padding: 40px 7%;
  margin-top: 40px;
  color: #6c827b;
}

footer h2 {
  color: #167d70;
  margin-bottom: 12px;
}

footer p {
  margin-top: 10px;
}

/* RESPONSIVE */
@media (max-width: 900px) {
  .categories {
    grid-template-columns: repeat(3, 1fr);
  }

  .products {
    grid-template-columns: repeat(2, 1fr);
  }

  .hero {
    padding: 35px;
  }

  .hero h1 {
    font-size: 40px;
  }

  nav {
    display: none;
  }
}

@media (max-width: 600px) {
  .hero {
    flex-direction: column;
    text-align: center;
  }

  .hero-content,
  .hero-image {
    width: 100%;
  }

  .hero h1 {
    font-size: 36px;
  }

  .categories {
    grid-template-columns: repeat(2, 1fr);
  }

  .promos {
    grid-template-columns: 1fr;
  }

  .services {
    grid-template-columns: repeat(2, 1fr);
  }

  .products {
    grid-template-columns: 1fr 1fr;
  }

  .product img {
    height: 160px;
  }

  .search {
    width: 110px;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">DIAT.</div>

  <nav>
    <a href="#home">Home</a>
    <a href="#categories">Categories</a>
    <a href="#products">Shop</a>
    <a href="#mission">Our Mission</a>
  </nav>

  <div class="actions">
    <input class="search" id="search" placeholder="Search products..." oninput="searchProducts()">
    <span>♡</span>
    <span>🛒 <b id="cartCount">0</b></span>
  </div>
</header>

<!-- HERO -->
<section class="hero" id="home">
  <div class="hero-content">
    <span class="tag">SMART LIVING • CLEANER FUTURE</span>

    <h1>Breathe Better.<br><span>Live Smarter.</span></h1>

    <p>
      Discover intelligent air care and eco-friendly technology
      designed to make your home healthier, fresher and smarter.
    </p>

    <a href="#products" class="btn">Explore Products →</a>
  </div>

  <div class="hero-image">
    <img src="https://images.unsplash.com/photo-1600210492486-724fe5c67fb0?auto=format&fit=crop&w=1000&q=85"
         alt="Modern minimalist living room">
  </div>
</section>

<!-- CATEGORIES -->
<section class="section" id="categories">
  <h2 class="section-title">Shop by Category</h2>

  <div class="categories">
    <div class="category"><div class="emoji">🌬️</div>Air Purifiers</div>
    <div class="category"><div class="emoji">❄️</div>Smart Cooling</div>
    <div class="category"><div class="emoji">🌿</div>Eco Products</div>
    <div class="category"><div class="emoji">🏠</div>Smart Home</div>
    <div class="category"><div class="emoji">🧹</div>Air Filters</div>
    <div class="category"><div class="emoji">⚡</div>Accessories</div>
  </div>
</section>

<!-- PROMOS -->
<section class="section">
  <div class="promos">
    <div class="promo">
      <h2>Cleaner Air Starts Here 🌿</h2>
      <p>Explore smarter air care technology for a fresher home.</p>
      <a href="#products" class="btn">Shop Air Care</a>
    </div>

    <div class="promo">
      <h2>Technology with a Purpose.</h2>
      <p>Designed around comfort, innovation and a greener tomorrow.</p>
      <a href="#mission" class="btn">Discover DIAT</a>
    </div>
  </div>
</section>

<!-- SERVICES -->
<section class="section">
  <div class="services">
    <div class="service">
      <div class="emoji">🚚</div>
      <b>Free Shipping</b>
      <p>On eligible orders</p>
    </div>

    <div class="service">
      <div class="emoji">🔒</div>
      <b>Secure Shopping</b>
      <p>Designed for safe checkout</p>
    </div>

    <div class="service">
      <div class="emoji">↩️</div>
      <b>Easy Returns</b>
      <p>Clear return policy</p>
    </div>

    <div class="service">
      <div class="emoji">💬</div>
      <b>Customer Support</b>
      <p>Here to help</p>
    </div>
  </div>
</section>

<!-- PRODUCTS -->
<section class="section" id="products">
  <h2 class="section-title">Trending Products</h2>

  <div class="products" id="productGrid">

    <div class="product">
      <img src="https://images.unsplash.com/photo-1585771724684-38269d6639fd?auto=format&fit=crop&w=600&q=80" alt="Air purifier">
      <div class="product-info">
        <h3>DIAT PureAir One</h3>
        <p>Smart Air Purifier</p>
        <div class="price">₹8,999 <span class="old-price">₹11,999</span></div>
        <button onclick="addToCart()">Add to Cart</button>
      </div>
    </div>

    <div class="product">
      <img src="https://images.unsplash.com/photo-1631541909065-9e5f8c1c1b85?auto=format&fit=crop&w=600&q=80" alt="Smart air purifier">
      <div class="product-info">
        <h3>DIAT PureAir Max</h3>
        <p>Advanced Air Care</p>
        <div class="price">₹14,499 <span class="old-price">₹18,999</span></div>
        <button onclick="addToCart()">Add to Cart</button>
      </div>
    </div>

    <div class="product">
      <img src="https://images.unsplash.com/photo-1584525932367-4f2f6c4b9f94?auto=format&fit=crop&w=600&q=80" alt="Smart cooling device">
      <div class="product-info">
        <h3>DIAT CoolFlow</h3>
        <p>Smart Cooling System</p>
        <div class="price">₹24,999 <span class="old-price">₹29,999</span></div>
        <button onclick="addToCart()">Add to Cart</button>
      </div>
    </div>

    <div class="product">
      <img src="https://images.unsplash.com/photo-1608043152269-423dbba4e7e1?auto=format&fit=crop&w=600&q=80" alt="Home technology">
      <div class="product-info">
        <h3>DIAT SmartHome Hub</h3>
        <p>Smart Home Control</p>
        <div class="price">₹5,499 <span class="old-price">₹7,499</span></div>
        <button onclick="addToCart()">Add to Cart</button>
      </div>
    </div>

  </div>
</section>

<!-- MISSION -->
<section class="mission" id="mission">
  <span class="tag">OUR VISION</span>
  <h1 style="margin-top:20px;">Innovation for a<br>healthier planet.</h1>

  <p>
    At DIAT, we believe technology should make life better without
    making the planet worse. We are exploring a future where intelligent
    devices, cleaner air and sustainable innovation work together
    to create better living spaces.
  </p>
</section>

<footer>
  <h2>DIAT.</h2>
  <p>Breathe Better. Live Smarter.</p>
  <p>Technology • Sustainability • Innovation</p>
  <p>© 2026 DIAT. Concept storefront.</p>
</footer>

<script>
let cart = 0;

function addToCart() {
  cart++;
  document.getElementById("cartCount").textContent = cart;
}

function searchProducts() {
  const value = document.getElementById("search").value.toLowerCase();
  const products = document.querySelectorAll(".product");

  products.forEach(product => {
    const text = product.textContent.toLowerCase();
    product.style.display = text.includes(value) ? "" : "none";
  });
}
</script>

</body>
</html>
