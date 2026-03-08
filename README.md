<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>CleanCity Initiative</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial;
}

body{
background:#f4f7f6;
}

header{
background:#2e7d32;
color:white;
padding:20px;
text-align:center;
}

nav{
background:#1b5e20;
padding:12px;
text-align:center;
}

nav a{
color:white;
margin:15px;
text-decoration:none;
font-weight:bold;
}

.hero{
height:400px;
background:linear-gradient(rgba(0,0,0,0.4),rgba(0,0,0,0.4)),
url("https://images.unsplash.com/photo-1500530855697-b586d89ba3ee");
background-size:cover;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
color:white;
text-align:center;
}

.hero h1{
font-size:45px;
}

.section{
padding:60px 20px;
text-align:center;
}

.cards{
display:flex;
flex-wrap:wrap;
justify-content:center;
}

.card{
background:white;
width:280px;
margin:15px;
padding:25px;
border-radius:10px;
box-shadow:0 5px 15px rgba(0,0,0,0.1);
transition:0.3s;
}

.card:hover{
transform:translateY(-8px);
}

.gallery{
display:flex;
flex-wrap:wrap;
justify-content:center;
}

.gallery img{
width:300px;
margin:10px;
border-radius:10px;
}

form{
max-width:400px;
margin:auto;
}

input,textarea{
width:100%;
padding:10px;
margin:10px 0;
border:1px solid #ccc;
border-radius:5px;
}

button{
background:#2e7d32;
color:white;
padding:10px 20px;
border:none;
border-radius:5px;
cursor:pointer;
}

footer{
background:#1b5e20;
color:white;
text-align:center;
padding:15px;
margin-top:40px;
}

</style>
</head>

<body>

<header>
<h2>CleanCity Initiative</h2>
<p>Waste Management Awareness & Community Cleanliness</p>
</header>

<nav>
<a href="#">Home</a>
<a href="#about">About</a>
<a href="#solutions">Solutions</a>
<a href="#gallery">Gallery</a>
<a href="#volunteer">Volunteer</a>
</nav>

<div class="hero">
<h1>Clean Community, Healthy Future</h1>
<p>Reduce • Reuse • Recycle</p>
</div>

<section class="section" id="about">

<h2>About Waste Management</h2>

<div class="cards">

<div class="card">
<h3>Dry Waste</h3>
<p>Plastic, paper, glass and metal materials that can be recycled.</p>
</div>

<div class="card">
<h3>Wet Waste</h3>
<p>Food scraps, vegetable peels and organic waste.</p>
</div>

<div class="card">
<h3>Hazardous Waste</h3>
<p>Batteries, chemicals and electronic waste.</p>
</div>

</div>

</section>

<section class="section" id="solutions">

<h2>Solutions</h2>

<div class="cards">

<div class="card">
<h3>Reduce</h3>
<p>Use fewer disposable products.</p>
</div>

<div class="card">
<h3>Reuse</h3>
<p>Reuse containers, bags and materials.</p>
</div>

<div class="card">
<h3>Recycle</h3>
<p>Recycle plastic, paper and glass.</p>
</div>

</div>

</section>

<section class="section" id="gallery">

<h2>Community Clean-Up Gallery</h2>

<div class="gallery">

<img src="https://images.unsplash.com/photo-1528323273322-d81458248d40">

<img src="https://images.unsplash.com/photo-1581579185169-8e3f28c06e64">

<img src="https://images.unsplash.com/photo-1618477247222-acbdb0e159b3">

</div>

</section>

<section class="section" id="volunteer">

<h2>Join as Volunteer</h2>

<form>

<input type="text" placeholder="Your Name">

<input type="email" placeholder="Email">

<textarea placeholder="Why do you want to join?"></textarea>

<button>Submit</button>

</form>

</section>

<footer>

<p>© 2026 CleanCity Initiative | Save Earth 🌍</p>

</footer>

</body>
</html>
