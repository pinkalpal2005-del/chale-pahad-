# chale-pahad-
kedarnath tungnath badrinath dham 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CHALE PAHAD | Himalayan Trek</title>

<link rel="stylesheet" href="style.css">

<link rel="stylesheet"
href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.6.0/css/all.min.css">

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

</head>

<body>

<header>

<nav>

<div class="logo">
🏔️ CHALE PAHAD
</div>

<ul>

<li><a href="#home">Home</a></li>

<li><a href="#about">About</a></li>

<li><a href="#package">Packages</a></li>

<li><a href="#gallery">Gallery</a></li>

<li><a href="#contact">Contact</a></li>

</ul>

</nav>

</header>

<section class="hero" id="home">

<div class="overlay">

<h1>Explore The Himalayas</h1>

<p>Kedarnath • Tungnath • Badrinath</p>

<h2>7 Days Adventure Trek</h2>

<h3>Only ₹9,999 / Person</h3>

<a href="https://wa.me/919897470192" class="btn">
Book Now
</a>

</div>

</section>

<section id="about">

<h2>About Chale Pahad</h2>

<p>

CHALE PAHAD is your trusted trekking partner.

Experience the beauty of Kedarnath, Tungnath and Badrinath with professional guidance.

Safe Journey • Best Experience • Affordable Price.

</p>

</section>

<section id="package">

<h2>Our Trek Package</h2>

<div class="card">

<h3>Kedarnath + Tungnath + Badrinath</h3>

<p><b>Duration:</b> 7 Days / 6 Nights</p>

<p><b>Price:</b> ₹9,999</p>

<h4>Included</h4>

<ul>

<li>Hotel Stay</li>

<li>Transport</li>

<li>Trek Guide</li>

<li>First Aid</li>

<li>Support Team</li>

</ul>

</div>

</section>

<section id="itinerary">

<h2>7 Days Itinerary</h2>

<div class="timeline">

<div>Day 1 - Haridwar → Guptkashi</div>

<div>Day 2 - Gaurikund → Kedarnath Trek</div>

<div>Day 3 - Kedarnath Darshan</div>

<div>Day 4 - Chopta</div>

<div>Day 5 - Tungnath & Chandrashila</div>

<div>Day 6 - Badrinath & Mana Village</div>

<div>Day 7 - Return Journey</div>

</div>

</section>

<section id="gallery">

<h2>Gallery</h2>

<div class="gallery">

<img src="images/kedarnath.jpg">

<img src="images/tungnath.jpg">

<img src="images/badrinath.jpg">

<img src="images/himalaya.jpg">

</div>

</section>

<section id="contact">

<h2>Contact Us</h2>

<p>

<i class="fa-solid fa-phone"></i>

9897470192

</p>

<p>

<i class="fa-solid fa-envelope"></i>

pinkalpal2005@gmail.com

</p>

<a href="https://wa.me/919897470192" class="btn">

WhatsApp Support

</a>

</section>

<footer>

<h3>CHALE PAHAD</h3>

<p>Adventure Starts Here.</p>

<p>

© 2026 CHALE PAHAD

</p>

</footer>

<script src="script.js"></script>

</body>

</html>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
    scroll-behavior:smooth;
}

body{
    background:#0d1117;
    color:#fff;
    line-height:1.7;
}

header{
    position:fixed;
    width:100%;
    top:0;
    left:0;
    background:rgba(0,0,0,.75);
    backdrop-filter:blur(10px);
    z-index:1000;
}

nav{
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:18px 8%;
}

.logo{
    font-size:28px;
    font-weight:bold;
    color:#4CAF50;
}

nav ul{
    list-style:none;
    display:flex;
}

nav ul li{
    margin-left:25px;
}

nav ul li a{
    color:white;
    text-decoration:none;
    transition:.3s;
}

nav ul li a:hover{
    color:#4CAF50;
}

.hero{
    height:100vh;
    background:url("https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?auto=format&fit=crop&w=1600&q=80") center/cover no-repeat;
    display:flex;
    justify-content:center;
    align-items:center;
}

.overlay{
    width:100%;
    height:100%;
    background:rgba(0,0,0,.55);
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    text-align:center;
    padding:20px;
}

.hero h1{
    font-size:60px;
}

.hero h2{
    margin-top:15px;
    color:#4CAF50;
}

.hero h3{
    margin:20px 0;
    color:#FFD700;
}

.btn{
    display:inline-block;
    background:#25D366;
    color:white;
    padding:14px 35px;
    border-radius:40px;
    text-decoration:none;
    transition:.3s;
    font-weight:bold;
}

.btn:hover{
    transform:scale(1.08);
}

section{
    padding:90px 8%;
}

section h2{
    text-align:center;
    margin-bottom:35px;
    color:#4CAF50;
}

.card{
    background:#161b22;
    padding:30px;
    border-radius:15px;
    max-width:700px;
    margin:auto;
}

.card ul{
    margin-top:15px;
    padding-left:20px;
}

.timeline{
    display:grid;
    gap:15px;
    max-width:700px;
    margin:auto;
}

.timeline div{
    background:#161b22;
    padding:18px;
    border-left:5px solid #4CAF50;
    border-radius:8px;
}

.gallery{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.gallery img{
    width:100%;
    height:250px;
    object-fit:cover;
    border-radius:15px;
    transition:.4s;
}

.gallery img:hover{
    transform:scale(1.05);
}

#contact{
    text-align:center;
}

#contact p{
    margin:15px 0;
    font-size:20px;
}

footer{
    background:#000;
    text-align:center;
    padding:30px;
    margin-top:40px;
}

@media(max-width:768px){

nav{
    flex-direction:column;
}

nav ul{
    flex-direction:column;
    text-align:center;
}

nav ul li{
    margin:10px 0;
}

.hero h1{
    font-size:38px;
}

.hero h2{
    font-size:24px;
}
}
// CHALE PAHAD Website Script

// Smooth fade animation on scroll
const sections = document.querySelectorAll("section");

const observer = new IntersectionObserver((entries)=>{
    entries.forEach(entry=>{
        if(entry.isIntersecting){
            entry.target.classList.add("show");
        }
    });
},{
    threshold:0.2
});

sections.forEach(section=>{
    section.classList.add("hidden");
    observer.observe(section);
});

// Navbar background change
window.addEventListener("scroll",()=>{
    const header=document.querySelector("header");

    if(window.scrollY>100){
        header.style.background="#000";
    }else{
        header.style.background="rgba(0,0,0,.75)";
    }
});

// Welcome message
window.onload=()=>{
    setTimeout(()=>{
        alert("🏔️ Welcome to CHALE PAHAD!\n\nBook your next Himalayan adventure with us.");
    },1000);
};

// Floating WhatsApp button
const whatsapp=document.createElement("a");

whatsapp.href="https://wa.me/919897470192";
whatsapp.target="_blank";
whatsapp.innerHTML="💬";

whatsapp.style.position="fixed";
whatsapp.style.right="20px";
whatsapp.style.bottom="20px";
whatsapp.style.width="60px";
whatsapp.style.height="60px";
whatsapp.style.borderRadius="50%";
whatsapp.style.background="#25D366";
whatsapp.style.color="white";
whatsapp.style.display="flex";
whatsapp.style.justifyContent="center";
whatsapp.style.alignItems="center";
whatsapp.style.fontSize="30px";
whatsapp.style.textDecoration="none";
whatsapp.style.boxShadow="0 5px 15px rgba(0,0,0,.4)";
whatsapp.style.zIndex="9999";

document.body.appendChild(whatsapp);
.hidden{
    opacity:0;
    transform:translateY(50px);
    transition:1s;
}

.show{
    opacity:1;
    transform:translateY(0);
}