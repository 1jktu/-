shop/
 ├── index.html
 ├── style.css
 └── script.js
html
 !DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="UTF-8" />
  <title>Інтернет-магазин</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
  <h1 id="title">Інтернет-магазин</h1>
  <div class="lang">
    <button onclick="setLang('uk')">UA</button>
    <button onclick="setLang('ru')">RU</button>
  </div>
</header>

<main class="products" id="products"></main>

<aside class="cart">
  <h2 id="cartTitle">Кошик</h2>
  <ul id="cartList"></ul>
</aside>

<script src="script.js"></script>
</body>
</html>
css
body {
  margin: 0;
  font-family: Inter, Arial, sans-serif;
  background: #f5f5f5;
  display: grid;
  grid-template-columns: 3fr 1fr;
}

header {
  grid-column: 1 / -1;
  background: #111;
  color: white;
  padding: 16px 24px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.products {
  padding: 24px;
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 20px;
}

.product {
  background: white;
  padding: 16px;
  border-radius: 12px;
  box-shadow: 0 8px 20px rgba(0,0,0,0.06);
}

.product button {
  margin-top: 10px;
  padding: 10px;
  width: 100%;
  border: none;
  border-radius: 8px;
  background: #111;
  color: white;
  cursor: pointer;
}

.cart {
  background: white;
  padding: 20px;
  border-left: 1px solid #ddd;
  }
javascript
  const products = [
  { id: 1, name: { uk: "Навушники", ru: "Наушники" }, price: 1200 },
  { id: 2, name: { uk: "Клавіатура", ru: "Клавиатура" }, price: 2400 },
  { id: 3, name: { uk: "Миша", ru: "Мышь" }, price: 900 },
];

let cart = [];
let lang = "uk";

function renderProducts() {
  const container = document.getElementById("products");
  container.innerHTML = "";

  products.forEach(p => {
    const div = document.createElement("div");
    div.className = "product";
    div.innerHTML = `
      <h3>${p.name[lang]}</h3>
      <p>${p.price} ₴</p>
      <button onclick="addToCart(${p.id})">
        ${lang === "uk" ? "До кошика" : "В корзину"}
      </button>
    `;
    container.appendChild(div);
  });
}

function addToCart(id) {
  cart.push(products.find(p => p.id === id));
  renderCart();
}

function renderCart() {
  const list = document.getElementById("cartList");
  list.innerHTML = "";
  cart.forEach(item => {
    const li = document.createElement("li");
    li.textContent = item.name[lang] + " — " + item.price + " ₴";
    list.appendChild(li);
  });
}

function setLang(l) {
  lang = l;
  document.getElementById("title").textContent =
    l === "uk" ? "Інтернет-магазин" : "Интернет-магазин";
  document.getElementById("cartTitle").textContent =
    l === "uk" ? "Кошик" : "Корзина";
  renderProducts();
  renderCart();
}

renderProducts();
