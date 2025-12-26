<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Phở Bản – Chuyên Gà</title>

<style>
body{margin:0;font-family:Arial;background:#f5f5f5}
header{background:#ee4d2d;color:#fff;padding:10px}
.header-box{display:flex;align-items:center;gap:10px}
.logo{font-weight:bold;font-size:18px}
.search{flex:1}
.search input{width:100%;padding:8px;border:none;border-radius:4px}
.cart-btn{background:#fff;color:#ee4d2d;padding:6px 10px;border-radius:20px;font-weight:bold;cursor:pointer}

.filter{display:flex;gap:6px;margin-top:8px}
.filter button{flex:1;padding:6px;border:none;border-radius:20px;background:#fff;color:#ee4d2d}

.container{padding:10px}
.products{display:grid;grid-template-columns:repeat(auto-fill,minmax(160px,1fr));gap:10px}
.product{background:#fff;border-radius:10px;padding:8px;box-shadow:0 2px 6px rgba(0,0,0,.1)}
.product img{width:100%;height:120px;object-fit:cover;border-radius:8px}
.product h3{font-size:14px;margin:6px 0}
.price{color:#ee4d2d;font-weight:bold}
.product button{width:100%;padding:6px;border:none;background:#ee4d2d;color:#fff;border-radius:6px}

#overlay{position:fixed;inset:0;background:rgba(0,0,0,.4);display:none;z-index:98}
#overlay.show{display:block}

#cartBox{position:fixed;right:-100%;top:0;width:100%;max-width:360px;height:100%;background:#fff;transition:.3s;padding:10px;overflow:auto;z-index:99}
#cartBox.show{right:0}
.cart-header{display:flex;justify-content:space-between;align-items:center}
.close-btn{border:none;background:none;font-size:18px;cursor:pointer}

.cart-item{display:flex;justify-content:space-between;border-bottom:1px solid #eee;padding:6px 0}
.qty{display:flex;gap:6px;align-items:center}
.qty button{width:26px;height:26px;border:none;background:#ee4d2d;color:#fff;border-radius:50%}
.total{color:#ee4d2d;font-weight:bold}
.order-btn{width:100%;padding:10px;margin-top:6px;border:none;background:#ee4d2d;color:#fff;border-radius:6px}
#qrBox img{width:100%;margin-top:10px}
</style>
</head>

<body>

<header>
  <div class="header-box">
    <div class="logo">Phở Bản</div>
    <div class="search"><input id="searchInput" placeholder="Tìm món ăn..."></div>
    <div class="cart-btn" onclick="toggleCart()">🛒 <span id="cartCount">0</span></div>
  </div>
  <div class="filter">
    <button onclick="filterType('all')">Tất cả</button>
    <button onclick="filterType('pho')">Phở</button>
    <button onclick="filterType('food')">Món khác</button>
    <button onclick="filterType('drink')">Đồ uống</button>
  </div>
</header>

<main class="container">
  <div class="products" id="productList"></div>
</main>

<div id="overlay" onclick="toggleCart()"></div>

<div id="cartBox">
  <div class="cart-header">
    <h3>🛒 Giỏ hàng</h3>
    <button class="close-btn" onclick="toggleCart()">✖</button>
  </div>
  <div id="cartItems"></div>
  <p class="total">Tổng: <span id="totalPrice">0</span>đ</p>
  <button class="order-btn" onclick="orderZalo()">📦 Gửi Zalo + QR</button>
  <button class="order-btn" onclick="printBill()">🧾 In hóa đơn A5</button>
  <div id="qrBox"></div>
</div>

<script>
// ===== MENU ĐẦY ĐỦ =====
const products=[
  // PHỞ GÀ
  {name:"Phở Gà Đùi",price:50000,type:"pho",img:"https://i.imgur.com/6U0ZQzF.jpg"},
  {name:"Phở Gà Cánh",price:50000,type:"pho",img:"https://i.imgur.com/6U0ZQzF.jpg"},
  {name:"Phở Gà Lườn",price:40000,type:"pho",img:"https://i.imgur.com/6U0ZQzF.jpg"},
  {name:"Phở Gà Phao Câu",price:40000,type:"pho",img:"https://i.imgur.com/6U0ZQzF.jpg"},
  {name:"Phở Gà Lưng",price:45000,type:"pho",img:"https://i.imgur.com/6U0ZQzF.jpg"},
  {name:"Phở Gà Lẫn",price:45000,type:"pho",img:"https://i.imgur.com/6U0ZQzF.jpg"},
  {name:"Phở Gà Đặc Biệt",price:60000,type:"pho",img:"https://i.imgur.com/6U0ZQzF.jpg"},

  // MÓN GÀ
  {name:"Gà Chặt 1/4 Con",price:180000,type:"food",img:"https://i.imgur.com/qhQ4R9n.jpg"},
  {name:"Gà Chặt 1/2 Con",price:350000,type:"food",img:"https://i.imgur.com/qhQ4R9n.jpg"},
  {name:"Gà Chặt Nguyên Con",price:650000,type:"food",img:"https://i.imgur.com/qhQ4R9n.jpg"},
  {name:"Gà Xé Phay",price:120000,type:"food",img:"https://i.imgur.com/qhQ4R9n.jpg"},
  {name:"Nộm Gà",price:80000,type:"food",img:"https://i.imgur.com/qhQ4R9n.jpg"},
  {name:"Chân Gà Luộc",price:10000,type:"food",img:"https://i.imgur.com/qhQ4R9n.jpg"},

  // ĐỒ ĂN KÈM
  {name:"Quẩy (2 cái)",price:5000,type:"food",img:"https://i.imgur.com/9XKJbQH.jpg"},
  {name:"Trứng Gà Non",price:10000,type:"food",img:"https://i.imgur.com/9XKJbQH.jpg"},
  {name:"Tràng Trứng Gà",price:30000,type:"food",img:"https://i.imgur.com/9XKJbQH.jpg"},

  // ĐỒ UỐNG
  {name:"Trà Đá",price:5000,type:"drink",img:"https://i.imgur.com/LmZy8bX.jpg"},
  {name:"Trà Nóng",price:5000,type:"drink",img:"https://i.imgur.com/LmZy8bX.jpg"},
  {name:"Coca Cola",price:15000,type:"drink",img:"https://i.imgur.com/LmZy8bX.jpg"},
  {name:"Pepsi",price:15000,type:"drink",img:"https://i.imgur.com/LmZy8bX.jpg"},
  {name:"Bia 333",price:20000,type:"drink",img:"https://i.imgur.com/LmZy8bX.jpg"},
  {name:"Bia Heineken",price:25000,type:"drink",img:"https://i.imgur.com/LmZy8bX.jpg"}
];

// ===== LOGIC GIỎ HÀNG (GIỮ NGUYÊN) =====
let cart=JSON.parse(localStorage.getItem("cart"))||{};
let currentType="all";
const list=document.getElementById("productList");
const searchInput=document.getElementById("searchInput");

function render(){
  list.innerHTML="";
  products
    .filter(p=>currentType==="all"||p.type===currentType)
    .filter(p=>p.name.toLowerCase().includes(searchInput.value.toLowerCase()))
    .forEach(p=>{
      list.innerHTML+=`
      <div class="product">
        <img src="${p.img}">
        <h3>${p.name}</h3>
        <div class="price">${p.price.toLocaleString()}đ</div>
        <button onclick="add('${p.name}',${p.price})">Thêm</button>
      </div>`;
    });
}
render();
searchInput.oninput=render;
function filterType(t){currentType=t;render();}

function add(name,price){
  if(!cart[name]) cart[name]={price,qty:0};
  cart[name].qty++; save();
}
function changeQty(name,delta){
  cart[name].qty+=delta;
  if(cart[name].qty<=0) delete cart[name];
  save();
}
function save(){localStorage.setItem("cart",JSON.stringify(cart));renderCart();}
function renderCart(){
  const box=document.getElementById("cartItems");
  let total=0,count=0; box.innerHTML="";
  for(let i in cart){
    total+=cart[i].price*cart[i].qty; count+=cart[i].qty;
    box.innerHTML+=`
    <div class="cart-item">
      <div>${i}<br>${cart[i].price.toLocaleString()}đ</div>
      <div class="qty">
        <button onclick="changeQty('${i}',-1)">−</button>
        ${cart[i].qty}
        <button onclick="changeQty('${i}',1)">+</button>
      </div>
    </div>`;
  }
  cartCount.innerText=count; totalPrice.innerText=total.toLocaleString();
}
renderCart();

function toggleCart(){cartBox.classList.toggle("show");overlay.classList.toggle("show");}
function orderZalo(){
  let text="ĐƠN PHỞ BẢN%0A",total=0;
  for(let i in cart){text+=`${i} x ${cart[i].qty}%0A`; total+=cart[i].price*cart[i].qty;}
  window.open("https://zalo.me/0827262685?text="+text);
  qrBox.innerHTML=`<img src="https://img.vietqr.io/image/MB-1234567890-compact2.png?amount=${total}">`;
}
function printBill(){
  let html="<h2>PHỞ BẢN</h2><hr>",total=0;
  for(let i in cart){html+=`${i} x ${cart[i].qty}<br>`; total+=cart[i].price*cart[i].qty;}
  html+=`<hr><b>Tổng: ${total.toLocaleString()}đ</b>`;
  const w=window.open("","","width=400,height=600"); w.document.write(html); w.print();
}
</script>

</body>
</html>
