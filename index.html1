
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#071b35">
<title>RBE SMART BANK</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;
 font-family:Arial,sans-serif;
 background:#071b35;
 color:white;
}
header{
 background:#102d50;
 padding:22px 15px;
 text-align:center;
 border-bottom:2px solid #e9b93f;
}
header h1{color:#f5c542;margin:0}
header p{color:#d5dfeb}
nav{
 display:flex;
 justify-content:center;
 flex-wrap:wrap;
 gap:10px;
 padding:15px;
 background:#0b2442;
}
button{
 background:#f5c542;
 color:#071b35;
 border:0;
 padding:12px 18px;
 border-radius:7px;
 font-weight:bold;
 cursor:pointer;
}
main{
 max-width:850px;
 margin:auto;
 padding:20px;
}
.card{
 background:#12385f;
 padding:22px;
 border-radius:12px;
 margin:18px 0;
 box-shadow:0 4px 12px #0004;
}
h2{color:#f5c542}
input{
 width:100%;
 padding:13px;
 margin:9px 0;
 border:1px solid #7890a8;
 border-radius:7px;
 font-size:16px;
}
.page{display:none}
.page.active{display:block}
.service{
 background:#1b4771;
 padding:15px;
 border-radius:8px;
 margin:10px 0;
}
footer{
 text-align:center;
 padding:25px;
 color:#bdc9d7;
 background:#102d50;
}
</style>
</head>
<body>

<header>
<h1>RBE SMART BANK</h1>
<p>Smart Banking for Everyone</p>
</header>

<nav>
<button onclick="showPage('home')">Home</button>
<button onclick="showPage('register')">Register</button>
<button onclick="showPage('login')">Login</button>
<button onclick="showPage('services')">Services</button>
</nav>

<main>

<section id="home" class="page active">
<div class="card">
<h2>Welcome to RBE SMART BANK</h2>
<p>Your future, our priority.</p>
<p>Experience modern digital banking.</p>
<button onclick="showPage('register')">
Get Started
</button>
</div>

<div class="card">
<h2>About Us</h2>
<p>RBE SMART BANK is a digital banking
platform prototype designed to make
banking services easier and smarter.</p>
</div>
</section>

<section id="register" class="page">
<div class="card">
<h2>Create Account</h2>
<form onsubmit="registerUser(event)">
<input id="fullname" placeholder="Full Name" required>
<input id="email" type="email"
placeholder="Email Address" required>
<input id="password" type="password"
placeholder="Create Password" required>
<button type="submit">Register</button>
</form>
<p id="registerMessage"></p>
</div>
</section>

<section id="login" class="page">
<div class="card">
<h2>Login</h2>
<form onsubmit="loginUser(event)">
<input id="loginEmail" type="email"
placeholder="Email Address" required>
<input id="loginPassword" type="password"
placeholder="Password" required>
<button type="submit">Login</button>
</form>
<p id="loginMessage"></p>
</div>
</section>

<section id="services" class="page">
<div class="card">
<h2>Our Services</h2>
<div class="service">Account Management</div>
<div class="service">Money Transfer</div>
<div class="service">Balance Checking</div>
<div class="service">Customer Support</div>
<div class="service">Digital Banking</div>
</div>
</section>

</main>

<footer>
<p>© 2026 RBE SMART BANK</p>
<p>Smart Banking for Everyone</p>
</footer>

<script>
function showPage(pageId){
 document.querySelectorAll('.page')
 .forEach(page=>page.classList.remove('active'));
 document.getElementById(pageId)
 .classList.add('active');
 window.scrollTo(0,0);
}

function registerUser(event){
 event.preventDefault();
 document.getElementById('registerMessage')
 .textContent =
 "Registration demo successful. Backend setup required.";
}

function loginUser(event){
 event.preventDefault();
 document.getElementById('loginMessage')
 .textContent =
 "Login demo. Secure authentication is not yet connected.";
}
</script>

</body>
</html>
