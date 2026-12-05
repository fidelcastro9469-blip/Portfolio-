<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Creative Portfolio</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  background: #090909;
  color: white;
  font-family: Arial, sans-serif;
  line-height: 1.6;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 8%;
  background: #111;
  position: sticky;
  top: 0;
  z-index: 10;
}

.logo {
  color: #d4af37;
  font-size: 22px;
  font-weight: bold;
}

nav a {
  color: white;
  text-decoration: none;
  margin-left: 18px;
  font-size: 14px;
}

nav a:hover {
  color: #d4af37;
}

.hero {
  min-height: 85vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 40px 20px;
  background: radial-gradient(circle, #252014, #090909 65%);
}

.hero h1 {
  font-size: clamp(38px, 8vw, 70px);
  line-height: 1.15;
}

.gold {
  color: #d4af37;
}

.hero p {
  max-width: 600px;
  margin: 20px 0;
  color: #bbb;
}

.btn {
  display: inline-block;
  padding: 13px 25px;
  background: #d4af37;
  color: #090909;
  text-decoration: none;
  font-weight: bold;
  border-radius: 5px;
  margin: 8px;
}

.btn:hover {
  background: white;
}

section {
  padding: 75px 8%;
}

.section-title {
  text-align: center;
  font-size: 32px;
  margin-bottom: 35px;
}

.about {
  text-align: center;
  max-width: 800px;
  margin: auto;
  color: #bbb;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 22px;
}

.card {
  background: #151515;
  border: 1px solid #333;
  border-radius: 12px;
  padding: 28px;
  transition: .3s;
}

.card:hover {
  transform: translateY(-7px);
  border-color: #d4af37;
}

.card h3 {
  color: #d4af37;
  margin-bottom: 12px;
}

.card p {
  color: #bbb;
}

.project {
  min-height: 190px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.project a {
  color: #d4af37;
  text-decoration: none;
  margin-top: 15px;
}

.skills {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 12px;
}

.skills span {
  background: #1b1b1b;
  border: 1px solid #d4af37;
  padding: 12px 20px;
  border-radius: 25px;
}

.contact {
  text-align: center;
  background: #121212;
}

.contact p {
  color: #bbb;
  margin: 15px;
}

footer {
  text-align: center;
  padding: 25px;
  background: #080808;
  color: #888;
}

.pricing {
  background: #101010;
  color: white;
  text-align: center;
}

.pricing h2 {
  color: #d6ad55;
  font-size: 32px;
  margin-bottom: 15px;
}

.price-grid {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 25px;
  margin-top: 30px;
}

.price-card {
  border: 2px solid #d6ad55;
  padding: 25px;
  border-radius: 15px;
  max-width: 280px;
  width: 100%;
  background: #151515;
}

.price-card h1 {
  color: #d6ad55;
  margin: 15px;
}

.price-card p {
  margin: 10px;
}

.price-card a {
  display: inline-block;
  background: #d6ad55;
  color: black;
  padding: 12px 22px;
  text-decoration: none;
  border-radius: 8px;
  margin-top: 15px;
  font-weight: bold;
}

@media(max-width: 600px) {
  header {
    flex-direction: column;
    gap: 12px;
  }

  nav a {
    margin: 0 7px;
    font-size: 12px;
  }

  section {
    padding: 55px 6%;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">FC CREATIVE DESIGNS.</div>
  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#projects">Projects</a>
    <a href="#pricing">Pricing</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<section class="hero" id="home">
  <h1>CREATIVE<br><span class="gold">DIGITAL</span> DESIGNER</h1>
  <p>
    I create modern websites, beautiful graphics
    and digital experiences that help businesses
    build their online presence.
  </p>
  <a href="#projects" class="btn">VIEW MY WORK</a>
  <a href="#contact" class="btn">HIRE ME</a>
</section>

<section id="about">
  <h2 class="section-title">About <span class="gold">Me</span></h2>
  <p class="about">
    I am a creative web developer and graphic designer
    passionate about building professional websites,
    creating attractive designs and turning ideas into
    digital experiences.
    <br><br>
    My goal is to help brands and businesses stand out
    through creativity, technology and modern design.
  </p>
</section>

<section id="services">
  <h2 class="section-title">My <span class="gold">Services</span></h2>
  <div class="grid">

    <div class="card">hi
      <h3>Web Development</h3>
      <p>Responsive websites, landing pages,
      business websites and online stores.</p>
    </div>

    <div class="card">
      <h3>Graphic Design</h3>
      <p>Posters, promotional graphics,
      social media designs and branding.</p>
    </div>

    <div class="card">
      <h3>Website Design</h3>
      <p>Modern layouts, attractive interfaces
      and user-friendly website experiences.</p>
    </div>

    <div class="card">
      <h3>Brand Identity</h3>
      <p>Creative visual concepts and
      consistent brand presentation.</p>
    </div>

  </div>
</section>

<section>
  <h2 class="section-title">My <span class="gold">Skills</span></h2>
  <div class="skills">
    <span>HTML</span>
    <span>CSS</span>
    <span>JavaScript</span>
    <span>Web Design</span>
    <span>Graphic Design</span>
    <span>Responsive Design</span>
    <span>Branding</span>
  </div>
</section>

<section id="projects">
  <h2 class="section-title">Featured <span class="gold">Projects</span></h2>

  <div class="grid">

    <div class="card project">
      <div>
        <h3>TEKI</h3>
        <p>Black and gold online product
        and marketing website.</p>
      </div>
      <a href="https://fidelcastro9469-blip.github.io/Teki/"
      target="_blank">VISIT PROJECT →</a>
    </div>

    <div class="card project">
      <div>
        <h3>RUBIDI</h3>
        <p>Fashion and clothing store
        website concept.</p>
      </div>
      <a href="#contact">PROJECT LINK COMING SOON →</a>
    </div>

    <div class="card project">
      <div>
        <h3>DUBAR</h3>
        <p>Creative digital project
        and website showcase.</p>
      </div>
      <a href="#contact">PROJECT DETAILS →</a>
    </div>

    <div class="card project">
      <div>
        <h3>GRAPHIC DESIGN</h3>
        <p>Creative graphics, promotional
        designs and visual concepts.</p>
      </div>
      <a href="#contact">VIEW MY WORK →</a>
    </div>

  </div>
</section>

<section class="pricing" id="pricing">
  <h2>OUR WEBSITE PACKAGES</h2>
  <p>Choose the perfect package for your business.</p>

  <div class="price-grid">

    <div class="price-card">
      <h3>BASIC</h3>
      <h1>$30</h1>
      <p>1–3 Pages</p>
      <p>Mobile-friendly design</p>
      <p>Contact section</p>
      <a href="mailto:fidelcastro9469@gmail.com?subject=Basic%20Website">
        GET STARTED
      </a>
    </div>

    <div class="price-card">
      <h3>PROFESSIONAL</h3>
      <h1>$120</h1>
      <p>4–7 Pages</p>
      <p>Premium design</p>
      <p>WhatsApp integration</p>
      <p>Products and services showcase</p>
      <a href="mailto:fidelcastro9469@gmail.com?subject=Professional%20Website">
        GET STARTED
      </a>
    </div>

    <div class="price-card">
      <h3>PREMIUM</h3>
      <h1>$250</h1>
      <p>Up to 10 Pages</p>
      <p>Advanced design</p>
      <p>E-commerce functionality</p>
      <p>Advanced features</p>
      <a href="mailto:fidelcastro9469@gmail.com?subject=Premium%20Website">
        GET STARTED
      </a>
    </div>

  </div>
</section>

<section class="contact" id="contact">
  <h2 class="section-title">Let's <span class="gold">Work Together</span></h2>
  <p>Have a website or graphic design project?</p>
  <p>Let's turn your idea into something amazing.</p>

  <a href="mailto:fidelcastro9469@gmail.com" class="btn">
    EMAIL ME
  </a>
</section>

<footer>
  <p>© 2026 FC Creative Designs. All Rights Reserved.</p>
  <p>Designed with creativity.</p>
</footer>

<section id="services" style="background:#101010;color:white;padding:60px 20px;text-align:center;">
<h2 style="color:#d6ad55;font-size:32px;">OUR SERVICES</h2>
<p>Creative solutions to grow your business.</p>

<div style="display:flex;flex-wrap:wrap;justify-content:center;gap:20px;">

<div style="border:1px solid #d6ad55;padding:25px;border-radius:12px;max-width:250px;">
<h3>Website Development</h3>
<p>Modern, responsive business websites.</p>
</div>

<div style="border:1px solid #d6ad55;padding:25px;border-radius:12px;max-width:250px;">
<h3>E-commerce Design</h3>
<p>Online stores that showcase your products.</p>
</div>

<div style="border:1px solid #d6ad55;padding:25px;border-radius:12px;max-width:250px;">
<h3>Graphic Design</h3>
<p>Creative graphics for your brand.</p>
</div>

<div style="border:1px solid #d6ad55;padding:25px;border-radius:12px;max-width:250px;">
<h3>Logo & Branding</h3>
<p>Professional visual brand identity.</p>
</div>

<div style="border:1px solid #d6ad55;padding:25px;border-radius:12px;max-width:250px;">
<h3>Social Media Design</h3>
<p>Eye-catching social media graphics.</p>
</div>

</div>
</section>

</body>
</html>
