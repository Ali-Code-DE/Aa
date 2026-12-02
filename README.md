
const express = require("express");

const app = express();
app.use(express.json());

const PORT = process.env.PORT || 3000;

// پایگاه داده موقت آزمایشی
const orders = new Map();

const products = [
  {
    id: "gift_demo",
    name: "بسته هدیه آزمایشی",
    price: 39000,
    description: "محصول نمایشی"
  },
  {
    id: "coin_demo",
    name: "بسته سکه آزمایشی",
    price: 59000,
    description: "محصول نمایشی"
  }
];

// صفحه اصلی
app.get("/", (req, res) => {
  res.send(`
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>فروشگاه آزمایشی</title>

<style>
body {
  font-family: Tahoma, Arial;
  background: #f3f4f6;
  margin: 0;
  color: #222;
}

.banner {
  background: #b91c1c;
  color: white;
  padding: 14px;
  text-align: center;
  font-weight: bold;
}

header {
  background: white;
  padding: 20px;
  text-align: center;
  font-size: 24px;
  color: #e85d04;
  font-weight: bold;
}

.container {
  max-width: 430px;
  margin: 25px auto;
  padding: 15px;
}

.card {
  background: white;
  padding: 20px;
  border-radius: 16px;
  margin-bottom: 15px;
  box-shadow: 0 4px 15px #0001;
}

.product {
  font-size: 18px;
  font-weight: bold;
}

.price {
  color: #e85d04;
  margin: 12px 0;
}

button {
  background: #e85d04;
  color: white;
  border: none;
  border-radius: 10px;
  padding: 14px;
  width: 100%;
  font-size: 15px;
  cursor: pointer;
}

.notice {
  font-size: 12px;
  color: #777;
  text-align: center;
  line-height: 2;
}
</style>
</head>

<body>

<div class="banner">
نسخه آزمایشی و جعلی — پرداخت واقعی نیست
</div>

<header>
فروشگاه نمایشی
</header>

<div class="container">

<div id="products"></div>

<div class="card">
  <div class="notice">
    این پروژه صرفاً برای آموزش و آزمایش رابط کاربری است.
    <br>
    هیچ پرداخت بانکی یا خرید مایکت انجام نمی‌شود.
  </div>
</div>

</div>

<script>
async function loadProducts() {
  const response = await fetch("/api/products");
  const products = await response.json();

  const container = document.getElementById("products");

  container.innerHTML = products.map(product => \`
    <div class="card">
      <div class="product">\${product.name}</div>
      <p>\${product.description}</p>
      <div class="price">\${product.price.toLocaleString("fa-IR")} تومان</div>
      <button onclick="createOrder('\${product.id}')">
        سفارش آزمایشی
      </button>
    </div>
  \`).join("");
}

async function createOrder(productId) {
  const response = await fetch("/api/orders", {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify({ productId })
  });

  const result = await response.json();

  if (!response.ok) {
    alert(result.error || "خطا");
    return;
  }

  alert(
    "سفارش آزمایشی ساخته شد\\n" +
    "شناسه: " + result.orderId +
    "\\nاین سفارش پرداخت واقعی نیست."
  );
}

loadProducts();
</script>

</body>
</html>
  `);
});

// دریافت محصولات
app.get("/api/products", (req, res) => {
  res.json(products);
});

// ایجاد سفارش آزمایشی
app.post("/api/orders", (req, res) => {
  const { productId } = req.body;

  const product = products.find(
    item => item.id === productId
  );

  if (!product) {
    return res.status(404).json({
      error: "محصول پیدا نشد"
    });
  }

  const orderId =
    "DEMO-" + Date.now() + "-" +
    Math.random().toString(36).slice(2, 8);

  const order = {
    orderId,
    productId: product.id,
    productName: product.name,
    amountToman: product.price,
    status: "demo_created",
    createdAt: new Date().toISOString()
  };

  orders.set(orderId, order);

  res.json({
    success: true,
    orderId,
    status: "demo_created",
    message: "سفارش آزمایشی ایجاد شد"
  });
});

// مشاهده سفارش آزمایشی
app.get("/api/orders/:orderId", (req, res) => {
  const order = orders.get(req.params.orderId);

  if (!order) {
    return res.status(404).json({
      error: "سفارش پیدا نشد"
    });
  }

  res.json(order);
});

// صفحه وضعیت آزمایشی
app.get("/payment/demo", (req, res) => {
  res.send(`
    <html lang="fa" dir="rtl">
    <meta charset="UTF-8">
    <h2>پرداخت آزمایشی</h2>
    <p>این صفحه پرداخت واقعی نیست.</p>
    </html>
  `);
});

app.listen(PORT, () => {
  console.log(
    "Demo server running on port " + PORT
  );
});
# Aa
