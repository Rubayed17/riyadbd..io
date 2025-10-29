# riyad.github.io
Personal portfolio website for Riyad Service | Logo Design — showcasing creative, modern, and professional logo designs for brands and businesses.  💼 Services:  Custom Logo Design  Brand Identity  Business Card &amp; Branding Assets   🚀 Visit Live: riyad.github.io
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Fiverr Seller — Riyad | Logo Design</title>
  <style>
    :root{--accent:#0b84ff;--bg:#f6f9fb;--text:#0b1220;--muted:#9aa4b2}
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter,system-ui,-apple-system,"Segoe UI",Roboto,"Helvetica Neue";background:var(--bg);color:var(--text);line-height:1.6}
    .wrap{max-width:1000px;margin:30px auto;padding:20px}
    header{display:flex;align-items:center;justify-content:space-between;gap:16px}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{width:56px;height:56px;border-radius:8px;background:linear-gradient(135deg,var(--accent),#5fd1ff);display:flex;align-items:center;justify-content:center;color:white;font-weight:700;font-size:22px}
    nav a{margin-left:14px;text-decoration:none;color:var(--text);font-weight:600}
    .hero{display:grid;grid-template-columns:1fr;gap:20px;padding:28px 0}
    .hero .title{font-size:30px;font-weight:800;margin:0}
    .hero p{margin:0;color:var(--muted)}
    .cta{margin-top:12px;display:flex;gap:12px;flex-wrap:wrap}
    .btn{background:var(--accent);color:white;padding:10px 16px;border-radius:8px;text-decoration:none;font-weight:700}
    .btn.ghost{background:transparent;color:var(--accent);border:2px solid var(--accent)}
    .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px;margin-top:20px}
    .card{background:white;padding:16px;border-radius:12px;box-shadow:0 6px 18px rgba(11,18,32,0.06)}
    .service-title{font-weight:700;margin:8px 0}
    .portfolio img{width:100%;height:150px;object-fit:cover;border-radius:8px}
    footer{margin-top:28px;padding:20px 0;color:var(--muted);text-align:center}
    @media(min-width:760px){
      .hero{grid-template-columns:1fr 360px;align-items:center}
      .hero .title{font-size:36px}
    }
    .contact-form{display:flex;flex-direction:column;gap:8px}
    .input, textarea{padding:10px;border-radius:8px;border:1px solid #e6eef8}
    textarea{min-height:110px;resize:vertical}
    .muted{color:var(--muted);font-size:14px}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="brand">
        <div class="logo">R</div>
        <div>
          <div style="font-weight:800">Riyad</div>
          <div class="muted" style="font-size:13px">Fiverr Seller • Logo Design</div>
        </div>
      </div>
      <nav>
        <a href="#services">Services</a>
        <a href="#portfolio">Portfolio</a>
        <a href="#reviews">Reviews</a>
        <a href="#contact">Contact</a>
      </nav>
    </header>

    <section class="hero">
      <div>
        <h1 class="title">Professional Logo Design — Fast, Creative & Reliable</h1>
        <p class="muted">Hi, I’m Riyad — a professional logo designer on Fiverr. I create modern, clean, and memorable logos that make your brand stand out.</p>

        <div class="cta">
          <a class="btn" href="#" target="_blank">View my Fiverr Gig</a>
          <a class="btn ghost" href="#contact">Contact Me</a>
        </div>

        <div class="grid" style="margin-top:18px">
          <div class="card">
            <div style="font-size:13px;color:var(--muted)">Experience</div>
            <div style="font-weight:800;font-size:18px;margin-top:6px">5+ Years in Design</div>
          </div>
          <div class="card">
            <div style="font-size:13px;color:var(--muted)">Delivery</div>
            <div style="font-weight:800;font-size:18px;margin-top:6px">On-Time & Revisions</div>
          </div>
          <div class="card">
            <div style="font-size:13px;color:var(--muted)">Guarantee</div>
            <div style="font-weight:800;font-size:18px;margin-top:6px">100% Client Satisfaction</div>
          </div>
        </div>
      </div>

      <div class="card" style="display:flex;flex-direction:column;gap:12px">
        <div style="font-weight:800">Sample Work</div>
        <img src="https://images.unsplash.com/photo-1519389950473-47ba0277781c?q=80&w=800&auto=format&fit=crop" alt="portfolio" style="width:100%;height:220px;object-fit:cover;border-radius:8px" />
        <div class="muted">Replace this image with your own logo designs.</div>
      </div>
    </section>

    <section id="services" style="margin-top:18px">
      <h2>My Services</h2>
      <div class="grid">
        <div class="card">
          <div style="font-size:13px;color:var(--muted)">Service</div>
          <div class="service-title">Custom Logo Design</div>
          <div class="muted">Unique, professional logos tailored to your brand.</div>
        </div>
        <div class="card">
          <div style="font-size:13px;color:var(--muted)">Service</div>
          <div class="service-title">Brand Identity Kit</div>
          <div class="muted">Includes logo, color palette, and typography guide.</div>
        </div>
        <div class="card">
          <div style="font-size:13px;color:var(--muted)">Service</div>
          <div class="service-title">Business Card Design</div>
          <div class="muted">Clean and professional business card layouts.</div>
        </div>
      </div>
    </section>

    <section id="portfolio" style="margin-top:22px">
      <h2>Portfolio</h2>
      <div class="grid portfolio">
        <div class="card"><img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?q=80&w=800&auto=format&fit=crop" alt="p1"><div style="margin-top:8px;font-weight:700">Logo Design A</div><div class="muted">Minimal & modern concept.</div></div>
        <div class="card"><img src="https://images.unsplash.com/photo-1503602642458-232111445657?q=80&w=800&auto=format&fit=crop" alt="p2"><div style="margin-top:8px;font-weight:700">Logo Design B</div><div class="muted">Creative abstract logo.</div></div>
        <div class="card"><img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?q=80&w=800&auto=format&fit=crop" alt="p3"><div style="margin-top:8px;font-weight:700">Logo Design C</div><div class="muted">Professional brand identity.</div></div>
      </div>
    </section>

    <section id="reviews" style="margin-top:22px">
      <h2>Client Reviews</h2>
      <div class="grid">
        <div class="card"><div style="font-weight:700">John D.</div><div class="muted">"Riyad delivered an amazing logo! Highly recommend."</div></div>
        <div class="card"><div style="font-weight:700">Sarah K.</div><div class="muted">"Very professional, quick revisions, and great communication."</div></div>
      </div>
    </section>

    <section id="contact" style="margin-top:22px">
      <h2>Contact Me</h2>
      <div class="grid">
        <div class="card">
          <div style="font-weight:700">Have a question?</div>
          <div class="muted" style="margin-bottom:10px">Send me a message or visit my Fiverr profile.</div>
          <div style="display:flex;flex-direction:column;gap:8px">
            <div class="muted">Email</div>
            <a class="btn" href="mailto:youremail@example.com">youremail@example.com</a>
            <div style="height:10px"></div>
            <div class="muted">Fiverr</div>
            <a class="btn ghost" href="#" target="_blank">View Fiverr Gig</a>
          </div>
        </div>

        <div class="card">
          <div style="font-weight:700;margin-bottom:8px">Quick Message</div>
          <form class="contact-form" onsubmit="event.preventDefault(); alert('Thanks! I’ll get back to you soon.');">
            <input class="input" type="text" placeholder="Your Name" required />
            <input class="input" type="email" placeholder="Your Email" required />
            <textarea placeholder="Your Message..." required></textarea>
            <button class="btn" type="submit">Send Message</button>
            <div class="muted">(This form works locally — for hosting, connect with Formspree or Netlify Forms)</div>
          </form>
        </div>
      </div>
    </section>

    <footer>
      © <span id="year"></span> Riyad • Fiverr Seller • Logo Design
    </footer>
  </div>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
