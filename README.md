<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cremmi</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{
background:#090909;
color:white;
font-family:Arial,sans-serif;
}
header{
padding:25px 8%;
display:flex;
justify-content:space-between;
align-items:center;
border-bottom:1px solid #292929;
}
.logo{
font-size:30px;
font-weight:bold;
color:#c084fc;
}
nav a{
color:white;
text-decoration:none;
margin-left:15px;
}
.hero{
text-align:center;
padding:110px 20px;
}
h1{font-size:50px}
h1 span{color:#c084fc}
p{color:#aaa;margin:20px 0}
button{
background:#a855f7;
color:white;
border:0;
padding:15px 30px;
border-radius:10px;
font-size:16px;
cursor:pointer;
}
.section{
padding:50px 20px;
text-align:center;
}
.cards{
display:flex;
justify-content:center;
flex-wrap:wrap;
gap:20px;
margin-top:30px;
}
.card{
background:#181818;
padding:35px;
border:1px solid #333;
border-radius:15px;
width:250px;
}
.card h3{color:#c084fc}
footer{
text-align:center;
padding:30px;
color:#777;
}
</style>
</head>
<body>
<header>
<div class="logo">Cremmi.</div>
<nav>
<a href="#home">Bosh sahifa</a>
<a href="#about">Biz haqimizda</a>
</nav>
</header>

<section class="hero" id="home">
<h1>Welcome to <span>Cremmi</span></h1>
<p>Yangi imkoniyatlar olamiga xush kelibsiz!</p>
<button onclick="alert('Cremmi ga xush kelibsiz!')">
Boshlash
</button>
</section>

<section class="section" id="about">
<h2>Cremmi imkoniyatlari</h2>
<div class="cards">
<div class="card">
<h3>Zamonaviy dizayn</h3>
<p>Chiroyli interfeys</p>
</div>
<div class="card">
<h3>Tezkorlik</h3>
<p>Tez va qulay platforma</p>
</div>
<div class="card">
<h3>Qulaylik</h3>
<p>Hamma uchun sodda</p>
</div>
</div>
</section>

<footer>
© 2026 Cremmi. Barcha huquqlar himoyalangan.
</footer>
</body>
</html>
