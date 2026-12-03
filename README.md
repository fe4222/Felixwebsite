<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Felix Market - Buy & Sell</title>
<style>
body{font-family:Arial;margin:0;background:#f2f2f2}
header{background:#008000;color:white;padding:20px;text-align:center}
header h1{margin:0}
.tabs{text-align:center;margin:10px}
.tabs button{padding:12px 20px;border:none;border-radius:20px;font-size:16px;margin:5px}
.active{background:#008000;color:white}
.card{background:white;margin:10px;padding:12px;border-radius:10px;box-shadow:0 0 5px #ccc}
.card img{width:100%;border-radius:10px}
.price{color:#008000;font-weight:bold;font-size:18px}
.buyBtn{background:#008000;color:white;border:none;padding:12px;width:100%;border-radius:8px;font-size:16px}
input,textarea,select{width:95%;padding:12px;margin:8px 0;border:1px solid #ccc;border-radius:8px;font-size:16px}
.sellBtn{background:#ff6600;color:white;border:none;padding:14px;width:100%;border-radius:8px;font-size:17px}
.hidden{display:none}
</style>
</head>
<body>

<header>
<h1>🛍️ FELIX MARKET</h1>
<p>Buy & Sell in Bahati - Nakuru</p>
<p>📞 WhatsApp: 0712 345 678</p>
</header>

<div class="tabs">
<button id="buyTab" class="active" onclick="showBuy()">🛒 BUY THINGS</button>
<button id="sellTab" onclick="showSell()">💰 SELL THINGS</button>
</div>

<!-- BUY PAGE -->
<div id="buyPage">
<div id="products"></div>
</div>

<!-- SELL PAGE -->
<div id="sellPage" class="hidden">
<div class="card">
<h2>Post What You Want To Sell</h2>
<input id="pName" placeholder="What are you selling? e.g. Shoes">
<input id="pPrice" type="number" placeholder="Price in KSh e.g. 1500">
<input id="pPhone" placeholder="Your WhatsApp Number e.g. 0712345678">
<textarea id="pDesc" placeholder="Describe it..."></textarea>
<input id="pImg" placeholder="Photo Link (optional)">
<button class="sellBtn" onclick="addProduct()">POST FOR SALE ✅</button>
<p id="msg" style="color:green;text-align:center"></p>
</div>
</div>

<script>
let products = [
{name:"Nike Shoes", price:2500, desc:"Strong & comfortable, Size 42", phone:"0712345678", img:"https://via.placeholder.com/400x250?text=Shoes"},
{name:"Smart Watch", price:3500, desc:"Waterproof, long battery", phone:"0712345678", img:"https://via.placeholder.com/400x250?text=Watch"},
{name:"School Bag", price:1200, desc:"Strong bag for school", phone:"0712345678", img:"https://via.placeholder.com/400x250?text=Bag"},
];

function showBuy(){
 document.getElementById('buyPage').classList.remove('hidden');
 document.getElementById('sellPage').classList.add('hidden');
 document.getElementById('buyTab').classList.add('active');
 document.getElementById('sellTab').classList.remove('active');
}
function showSell(){
 document.getElementById('buyPage').classList.add('hidden');
 document.getElementById('sellPage').classList.remove('hidden');
 document.getElementById('buyTab').classList.remove('active');
 document.getElementById('sellTab').classList.add('active');
}
function showProducts(){
 let html = "";
 products.forEach(p=>{
  html += `<div class="card"><img src="${p.img}"><h3>${p.name}</h3><p>${p.desc}</p><p class="price">KSh ${p.price}</p><p> Seller: ${p.phone}</p><button class="buyBtn" onclick="buy('${p.name}','${p.price}','${p.phone}')">Buy Now on WhatsApp</button></div>`;
 });
 document.getElementById('products').innerHTML = html;
}
function buy(name,price,phone){
 let num = "254" + phone.substring(1);
 window.open("https://wa.me/"+num+"?text="+encodeURIComponent("Hello, I want to buy "+name+" for KSh "+price));
}
function addProduct(){
 let name = document.getElementById('pName').value;
 let price = document.getElementById('pPrice').value;
 let phone = document.getElementById('pPhone').value;
 let desc = document.getElementById('pDesc').value;
 let img = document.getElementById('pImg').value || "https://via.placeholder.com/400x250?text=For+Sale";
 if(!name || !price || !phone){ alert("Please fill Name, Price and Phone"); return; }
 products.unshift({name:name, price:price, desc:desc, phone:phone, img:img});
 showProducts(); showBuy();
 document.getElementById('msg').innerHTML = "Posted! People can now buy it.";
 alert("Your item is now for sale!");
}
showProducts();
</script>
</body>
</html>
