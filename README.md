<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>RK-Mart</title>
<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background-color:#4628f0;
}

/* Header */
.header {
  background-color: #4628f0;
  padding: 12px;
  display: flex;
  align-items: center;
  color: white;
}

.logo {
  font-size: 22px;
  font-weight: bold;
  margin-right: 30px;
}

.search {
  flex: 1;
}

.search input {
  width: 90%;
  padding: 8px;
  border: none;
  border-radius: 2px;
}

.cart {
  margin-left: 20px;
  font-weight: bold;
  cursor: pointer;
}

/* Categories */
.categories {
  display: flex;
  justify-content: space-around;
  background: white;
  padding: 15px 0;
}

.category {
  font-size: 14px;
  cursor: pointer;
}

/* Products */
.products {
  display: flex;
  flex-wrap: wrap;
  padding: 20px;
  justify-content: center;
}

.product {
  background: white;
  width: 200px;
  margin: 10px;
  padding: 15px;
  text-align: center;
  box-shadow: 0 0 5px #ccc;
}

.product img {
  width: 150px;
  height: 150px;
}

.product button {
  background: #ff9f00;
  border: none;
  padding: 8px;
  width: 100%;
  cursor: pointer;
  font-weight: bold;
}

/* Cart Modal */
#cartModal {
  display: none;
  position: fixed;
  top: 60px;
  right: 20px;
  width: 300px;
  max-height: 400px;
  overflow-y: auto;
  background: white;
  box-shadow: 0 0 10px #000;
  padding: 15px;
  z-index: 1000;
}

.cart-item {
  display: flex;
  justify-content: space-between;
  margin-bottom: 10px;
}

/* Footer */
footer {
  text-align: center;
  padding: 20px;
  margin-top: 40px;
  background: rgba(0, 0, 0, 0.5);
  font-size: 0.9rem;
  color: #cccccc;
}
</style>
</head>
<body>

<!-- Header -->
<div class="header">
  <div class="logo">RK-Mart</div>
  <div class="search">
    <input type="text" id="searchInput" placeholder="Search for products, brands and more">
  </div>
  <div class="cart" onclick="toggleCart()">
    Cart <span class="cart-count" id="cartCount">0</span>
  </div>
</div>

<!-- Categories -->
<div class="categories">
  <div class="category">Mobiles</div>
  <div class="category">Fashion</div>
  <div class="category">Electronics</div>
  <div class="category">Home</div>
  <div class="category">Beauty</div>
</div>

<!-- Products -->
<div class="products" id="productsContainer">
  <div class="product">
  <img src="https://rukminim2.flixcart.com/image/312/312/xif0q/mobile/i/b/d/-original-imahfz2tuqdczpfg.jpeg?q=70" alt="Samsung S24">
  <h4>samgsang S24</h4>
  <p>₹70,999</p>
  <button onclick="addToCart('samgsang S24', 70999)">Add to Cart</button>
</div>

  <div class="product">
    <img src="https://rukminim2.flixcart.com/image/312/312/xif0q/mobile/f/k/e/-original-imahbfd4zqn9zazz.jpeg?q=70">
    <h4>oppo k13</h4>
    <p>₹35,000</p>
    <button onclick="addToCart('oppo k13', 35000)">Add to Cart</button>
  </div>
  <div class="product">
    <img src="https://rukminim2.flixcart.com/image/312/312/xif0q/mobile/b/i/i/yuva-5g-lxx510-lava-original-imaheszfntdzhk3b.jpeg?q=70">
    <h4>LAVA YUVA </h4>
    <p>₹27,999</p>
    <button onclick="addToCart('LAVA YUVA ', 27999)">Add to Cart</button>
  </div>
  <div class="product">
    <img src="https://rukminim2.flixcart.com/image/312/312/xif0q/mobile/w/w/v/-original-imah924swck3m4tw.jpeg?q=70">
    <h4>Vivo T3 Pro</h4>
    <p>₹21,299</p>
    <button onclick="addToCart('Vivo T3 Pro', 21299)">Add to Cart</button>
  </div>
  <div class="product">
    <img src="https://rukminim2.flixcart.com/image/312/312/xif0q/mobile/g/j/d/-original-imagtqqddnkayg4x.jpeg?q=70">
    <h4>Realme 11</h4>
    <p>₹19,499</p>
    <button onclick="addToCart('Realme 11', 19499)">Add to Cart</button>
  </div>
  <div class="product">
    <img src="https://rukminim2.flixcart.com/image/312/312/xif0q/mobile/t/h/6/-original-imagnrhk2jpnnajr.jpeg?q=70">
    <h4>Samsung A54</h4>
    <p>₹42,999</p>
    <button onclick="addToCart('Samsung A54', 42999)">Add to Cart</button>
  </div>
  <div class="product">
    <img src="https://rukminim2.flixcart.com/image/312/312/xif0q/mobile/m/o/b/-original-imaghx9qkugtbfrn.jpeg?q=70">
    <h4>iPhone 14</h4>
    <p>₹79,999</p>
    <button onclick="addToCart('iPhone 14', 79999)">Add to Cart</button>
  </div>
  <div class="product">
    <img src="https://rukminim2.flixcart.com/image/312/312/xif0q/mobile/t/9/8/-original-imagpgsg2hvvtcef.jpeg?q=70">
    <h4>Redmi Note 12</h4>
    <p>₹14,999</p>
    <button onclick="addToCart('Redmi Note 12', 14999)">Add to Cart</button>
  </div>
  <div class="product">
    <img src="https://rukminim2.flixcart.com/image/312/312/xif0q/mobile/t/s/y/narzo-60-5g-rmx3750-realme-original-imagrht2yzyc2jyj.jpeg?q=70">
    <h4>Realme Narzo 60</h4>
    <p>₹12,499</p>
    <button onclick="addToCart('Realme Narzo 60', 12499)">Add to Cart</button>
  </div>
  <div class="product">
    <img src="https://rukminim2.flixcart.com/image/312/312/xif0q/mobile/n/v/2/-original-imagmkjfjwtzhaag.jpeg?q=70">
    <h4>Poco X5 Pro</h4>
    <p>₹18,999</p>
    <button onclick="addToCart('Poco X5 Pro', 18999)">Add to Cart</button>
  </div>
  <div class="product">
    <img src="https://rukminim2.flixcart.com/image/312/312/xif0q/mobile/h/a/i/z7-5g-i2207-iqoo-original-imagz5ysb4wnfehk.jpeg?q=70">
    <h4>iQOO Z7</h4>
    <p>₹21,499</p>
    <button onclick="addToCart('iQOO Z7', 21499)">Add to Cart</button>
  </div>
  <div class="product">
    <img src="https://rukminim2.flixcart.com/image/612/612/xif0q/mobile/c/3/d/-original-imagdc8mjnhxbgxj.jpeg?q=70">
    <h4>Samsung M33</h4>
    <p>₹16,999</p>
    <button onclick="addToCart('Samsung M33', 16999)">Add to Cart</button>
  </div>
  <div class="product">
    <img src="https://rukminim2.flixcart.com/image/312/312/l432ikw0/mobile/5/b/u/-original-imagffsdjdyecs2e.jpeg?q=70">
    <h4>Motorola G82</h4>
    <p>₹15,499</p>
    <button onclick="addToCart('Motorola G82', 15499)">Add to Cart</button>
  </div>
  <div class="product">
    <img src="https://rukminim2.flixcart.com/image/312/312/l2f20sw0/mobile/m/u/l/-original-imagdr8zrzz2erjg.jpeg?q=70">
    <h4>Nokia G21</h4>
    <p>₹11,999</p>
    <button onclick="addToCart('Nokia G21', 11999)">Add to Cart</button>
  </div>
  <div class="product">
    <img src="https://rukminim2.flixcart.com/image/312/312/xif0q/mobile/j/t/v/-original-imahavdv28z4nrkn.jpeg?q=70">
    <h4>Vivo Y76</h4>
    <p>₹17,499</p>
    <button onclick="addToCart('Vivo Y76', 17499)">Add to Cart</button>
  </div>
  <div class="product">
    <img src="https://rukminim2.flixcart.com/image/312/312/xif0q/mobile/y/z/r/-original-imagkp8yzvqffyhc.jpeg?q=70">
    <h4>Realme 10 Pro+</h4>
    <p>₹19,999</p>
    <button onclick="addToCart('Realme 10 Pro+', 19999)">Add to Cart</button>
  </div>
  <div class="product">
    <img src="https://rukminim2.flixcart.com/image/312/312/xif0q/mobile/6/v/t/reno-13-5g-cph2689-oppo-original-imahctvgxhfejn3g.jpeg?q=70">
    <h4>Oppo Reno 9</h4>
    <p>₹28,499</p>
    <button onclick="addToCart('Oppo Reno 9', 28499)">Add to Cart</button>
  </div>
  <div class="product">
    <img src="https://rukminim2.flixcart.com/image/312/312/xif0q/mobile/h/d/9/-original-imagtc2qzgnnuhxh.jpeg?q=70">
    <h4>iPhone 15</h4>
    <p>₹99,999</p>
    <button onclick="addToCart('iPhone 15', 99999)">Add to Cart</button>
  </div>
</div>

<!-- Cart Modal -->
<div id="cartModal">
  <h3>My Cart</h3>
  <div id="cartItems"></div>
  <strong>Total: ₹<span id="cartTotal">0</span></strong>
</div>

<!-- Footer -->
<footer>
  © 2026 RK-Domain | All Rights Reserved 
  <a href="https://www.instagram.com/rk_omx_7" target="_blank" style="margin-left:10px;">
    <img src="https://upload.wikimedia.org/wikipedia/commons/a/a5/Instagram_icon.png" 
         alt="Instagram" 
         style="width:20px; height:20px; vertical-align:middle;">
  </a>
  <a href="https://www.youtube.com/@RKEmpirez" target="_blank" style="margin-left:10px;">
    <img src="https://upload.wikimedia.org/wikipedia/commons/4/42/YouTube_icon_%282013-2017%29.png" 
         alt="YouTube" 
         style="width:20px; height:20px; vertical-align:middle;">
  </a>
</footer>

<script>
let cart = [];

// CART
function addToCart(name, price) {
  cart.push({name, price});
  updateCart();
}

function updateCart() {
  document.getElementById("cartCount").textContent = cart.length;
  const items = document.getElementById("cartItems");
  const total = document.getElementById("cartTotal");
  items.innerHTML = "";
  let sum = 0;

  cart.forEach((item, i) => {
    sum += item.price;
    items.innerHTML += `
      <div class="cart-item">
        ${item.name}
        <button onclick="removeFromCart(${i})">X</button>
      </div>`;
  });

  total.textContent = sum;
}

function removeFromCart(i) {
  cart.splice(i,1);
  updateCart();
}

function toggleCart() {
  const modal = document.getElementById("cartModal");
  modal.style.display = modal.style.display === "block" ? "none" : "block";
}

// SEARCH (move matching items to top)
document.getElementById("searchInput").addEventListener("input", function () {
  const value = this.value.toLowerCase();
  const container = document.getElementById("productsContainer");
  const products = Array.from(container.children);

  const match = [];
  const noMatch = [];

  products.forEach(p => {
    p.querySelector("h4").textContent.toLowerCase().includes(value)
      ? match.push(p)
      : noMatch.push(p);
  });

  container.innerHTML = "";
  match.concat(noMatch).forEach(p => container.appendChild(p));
});
</script>

</body>
</html>


