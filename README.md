<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BlushBloom Beauty | Glow with Confidence</title>

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:'Segoe UI',sans-serif;
}

/* Pink luxury gradient */
body{
  background: linear-gradient(120deg,#ff9a9e,#fecfef,#fcb69f,#ffdde1);
  background-size:400% 400%;
  animation:bgmove 12s infinite alternate;
}

@keyframes bgmove{
  0%{background-position:0% 50%}
  100%{background-position:100% 50%}
}

/* NAVBAR */
nav{
  background:rgba(255,105,180,0.9);
  color:white;
  padding:18px 40px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  position:sticky;
  top:0;
}

.logo{
  font-size:26px;
  font-weight:bold;
  letter-spacing:1px;
}

nav ul{
  list-style:none;
  display:flex;
  gap:25px;
}

nav li{
  cursor:pointer;
  transition:0.3s;
}

nav li:hover{
  color:#fff0f5;
}

/* HERO */
.hero{
  text-align:center;
  padding:100px 20px;
  color:#8b004b;
}

.hero h1{
  font-size:55px;
  margin-bottom:15px;
}

.hero p{
  font-size:22px;
  margin-bottom:30px;
}

.btn{
  background:#ff69b4;
  color:white;
  border:none;
  padding:15px 35px;
  border-radius:30px;
  font-size:18px;
  font-weight:bold;
  cursor:pointer;
  transition:0.3s;
}

.btn:hover{
  transform:scale(1.1);
  background:#ff1493;
}

/* SECTION */
.section{
  padding:60px 40px;
}

.title{
  text-align:center;
  color:#8b004b;
  font-size:38px;
  margin-bottom:40px;
}

/* PRODUCTS */
.grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
  gap:30px;
}

.card{
  background:white;
  border-radius:20px;
  padding:20px;
  text-align:center;
  box-shadow:0 12px 25px rgba(0,0,0,0.2);
  transition:0.3s;
}

.card:hover{
  transform:translateY(-10px);
}

.card img{
  width:100%;
  height:250px;
  object-fit:cover;
  border-radius:15px;
}

.price{
  color:#ff1493;
  font-weight:bold;
  margin:10px 0;
}

/* ABOUT */
.about{
  background:white;
  border-radius:25px;
  padding:50px;
  text-align:center;
  line-height:1.8;
  box-shadow:0 12px 25px rgba(0,0,0,0.2);
}

/* FOOTER */
footer{
  background:#ff69b4;
  color:white;
  text-align:center;
  padding:20px;
  margin-top:50px;
}

@media(max-width:768px){
  .hero h1{
    font-size:40px;
  }
}
</style>
</head>

<body>

<nav>
  <div class="logo">BlushBloom Beauty</div>
  <ul>
    <li>Home</li>
    <li>Shop</li>
    <li>About</li>
    <li>Contact</li>
  </ul>
</nav>

<section class="hero">
  <h1>Glow with Confidence 💖</h1>
  <p>Luxury • Vegan • Skin-Friendly Makeup</p>
  <button class="btn">Shop Now</button>
</section>

<section class="section">
  <h2 class="title">Best Sellers</h2>
  <div class="grid">

    <div class="card">
      <img src="https://images.unsplash.com/photo-1585386959984-a4155223166b" alt="">
      <h3>Matte Pink Lipstick</h3>
      <div class="price">$18</div>
    </div>

    <div class="card">
      <img src="https://images.unsplash.com/photo-1600185365483-26d7d0d5f0f6" alt="">
      <h3>Soft Glow Blush</h3>
      <div class="price">$22</div>
    </div>

    <div class="card">
      <img src="https://images.unsplash.com/photo-1600185365926-3a2ce3cdbb41" alt="">
      <h3>Radiant Highlighter</h3>
      <div class="price">$25</div>
    </div>

  </div>
</section>

<section class="section">
  <div class="about">
    <h2>About BlushBloom</h2>
    <p>
      BlushBloom Beauty is a digital-first cosmetic brand targeting
      Gen Z and millennial consumers through Instagram marketing,
      influencer collaborations, and online ads. Our mission is to
      provide affordable luxury makeup that enhances natural beauty.
    </p>
  </div>
</section>

<footer>
  © 2026 BlushBloom Beauty | Digital Marketing Project
</footer>

</body>
</html>
