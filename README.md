# Lesedi-Light-Co
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lesedi Light Co. | Digital Agency</title>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        /* Global Styles */
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Montserrat', sans-serif; }
        body { color: #222; background-color: #fff; line-height: 1.6; }
        a { text-decoration: none; color: inherit; }
        h1, h2, h3 { font-weight: 700; }
        button { cursor: pointer; }

        /* Container */
        .container { width: 90%; max-width: 1200px; margin: auto; }

        /* Header */
        header { padding: 20px 0; display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid #eee; }
        header .logo { font-size: 1.8rem; font-weight: 700; color: #bfa14f; }
        nav a { margin-left: 20px; font-weight: 600; color: #222; }
        nav a:hover { color: #bfa14f; }

        /* Hero Section */
        .hero { display: flex; flex-direction: column; align-items: center; text-align: center; padding: 100px 20px; background: #fdfaf5; }
        .hero h1 { font-size: 2.5rem; margin-bottom: 20px; }
        .hero p { font-size: 1.2rem; margin-bottom: 30px; color: #555; }
        .hero .btn { padding: 12px 30px; margin: 5px; border: none; border-radius: 4px; font-weight: 600; }
        .btn-primary { background: #bfa14f; color: #fff; }
        .btn-secondary { background: #fff; color: #bfa14f; border: 2px solid #bfa14f; }

        /* Sections */
        section { padding: 80px 0; }
        section h2 { text-align: center; font-size: 2rem; margin-bottom: 40px; color: #222; }
        section p { text-align: center; max-width: 800px; margin: 0 auto 40px; color: #555; }

        /* Services Grid */
        .services-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 30px; }
        .service-card { background: #fdfaf5; padding: 30px; border-radius: 10px; text-align: center; transition: transform 0.3s; }
        .service-card:hover { transform: translateY(-5px); }
        .service-card h3 { margin-bottom: 15px; color: #bfa14f; }
        .service-card p { margin-bottom: 20px; color: #555; }
        .service-card .btn { font-size: 0.9rem; }

        /* Why Choose Us List */
        .why-list { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; text-align: center; }
        .why-item { background: #fdfaf5; padding: 20px; border-radius: 8px; }
        .why-item::before { content: "✔"; color: #bfa14f; margin-right: 10px; }

        /* How It Works Steps */
        .steps { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 30px; text-align: center; }
        .step { padding: 20px; border-radius: 10px; background: #fdfaf5; }
        .step h3 { color: #bfa14f; margin-bottom: 10px; }

        /* Testimonials */
        .testimonials { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 30px; }
        .testimonial { background: #fdfaf5; padding: 20px; border-radius: 10px; font-style: italic; }

        /* CTA Section */
        .cta { background: #bfa14f; color: #fff; text-align: center; padding: 60px 20px; border-radius: 10px; }
        .cta h2 { margin-bottom: 20px; }
        .cta .btn { background: #fff; color: #bfa14f; border: none; }

        /* Footer */
        footer { background: #222; color: #fff; text-align: center; padding: 40px 20px; margin-top: 60px; }
        footer a { color: #bfa14f; margin: 0 10px; }

        /* Responsive */
        @media(max-width:768px) { .hero h1 { font-size: 2rem; } }
    </style>
</head>
<body>

<!-- Header -->
<header class="container">
    <div class="logo">Lesedi Light Co.</div>
    <nav>
        <a href="#home">Home</a>
        <a href="#services">Services</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<!-- Hero -->
<section class="hero" id="home">
    <h1>Helping Businesses Turn Social Media Into Sales</h1>
    <p>Professional social media management, strategy, and digital growth solutions for growing brands.</p>
    <div>
        <button class="btn btn-primary">Book Free Consultation</button>
        <button class="btn btn-secondary">View Packages</button>
    </div>
</section>

<!-- What We Do -->
<section>
    <div class="container">
        <h2>What We Do</h2>
        <p>Lesedi Light Co. helps small and growing businesses build consistent, strategic, and results-driven online presence through structured content management and digital marketing solutions.</p>
    </div>
</section>

<!-- Services Overview -->
<section id="services">
    <div class="container">
        <h2>Our Services</h2>
        <div class="services-grid">
            <div class="service-card">
                <h3>Social Media Management</h3>
                <p>Structured posting, content calendars, and analytics reporting to grow your brand online.</p>
                <button class="btn btn-secondary">Learn More</button>
            </div>
            <div class="service-card">
                <h3>Content Strategy</h3>
                <p>Results-driven content plans tailored to your audience for maximum engagement and growth.</p>
                <button class="btn btn-secondary">Learn More</button>
            </div>
            <div class="service-card">
                <h3>Paid Advertising</h3>
                <p>Targeted campaigns that convert clicks into leads and sales with measurable ROI.</p>
                <button class="btn btn-secondary">Learn More</button>
            </div>
            <div class="service-card">
                <h3>Website Design</h3>
                <p>Premium websites and landing pages designed to convert visitors into paying customers.</p>
                <button class="btn btn-secondary">Learn More</button>
            </div>
        </div>
    </div>
</section>

<!-- Why Choose Us -->
<section>
    <div class="container">
        <h2>Why Choose Us</h2>
        <div class="why-list">
            <div class="why-item">Structured monthly planning</div>
            <div class="why-item">Consistent content delivery</div>
            <div class="why-item">Results-focused approach</div>
            <div class="why-item">Affordable packages</div>
            <div class="why-item">Professional communication</div>
        </div>
    </div>
</section>

<!-- How It Works -->
<section>
    <div class="container">
        <h2>How It Works</h2>
        <div class="steps">
            <div class="step">
                <h3>Step 1</h3>
                <p>Consultation: Understanding your goals and business needs.</p>
            </div>
            <div class="step">
                <h3>Step 2</h3>
                <p>Strategy & Planning: Custom content calendar and ad strategy.</p>
            </div>
            <div class="step">
                <h3>Step 3</h3>
                <p>Execution: Posting, ad campaigns, and website updates.</p>
            </div>
            <div class="step">
                <h3>Step 4</h3>
                <p>Growth & Reporting: Analytics tracking and optimization.</p>
            </div>
        </div>
    </div>
</section>

<!-- Testimonials -->
<section>
    <div class="container">
        <h2>Testimonials</h2>
        <div class="testimonials">
            <div class="testimonial">"Lesedi Light Co. transformed our social media strategy and doubled our leads in 3 months!"</div>
            <div class="testimonial">"Professional, reliable, and results-driven. Highly recommend their services."</div>
        </div>
    </div>
</section>

<!-- CTA -->
<section class="cta">
    <h2>Ready to Elevate Your Brand?</h2>
    <button class="btn">Book Your Free Consultation Today</button>
</section>

<!-- Footer -->
<footer>
    <p>&copy; 2026 Lesedi Light Co. | <a href="mailto:info@lesedilightco.com">info@lesedilightco.com</a> | <a href="https://wa.me/27600000000">WhatsApp</a></p>
</footer>

</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Services | Lesedi Light Co.</title>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="style.css">
</head>
<body>
<header class="container">
    <div class="logo">Lesedi Light Co.</div>
    <nav>
        <a href="index.html">Home</a>
        <a href="services.html">Services</a>
        <a href="about.html">About</a>
        <a href="contact.html">Contact</a>
    </nav>
</header>

<section>
    <div class="container">
        <h2>Our Services</h2>
        <p>We help ambitious businesses grow through strategic, results-driven digital solutions.</p>

        <!-- Social Media Management -->
        <div class="service-card">
            <h3>Social Media Management</h3>
            <p>Structured posting, content calendars, engagement tracking, and analytics reporting for all major platforms.</p>
            <h4>Packages:</h4>
            <ul>
                <li>Starter – R2,000</li>
                <li>Standard – R3,500</li>
                <li>Full – R5,000</li>
            </ul>
            <p>Optional Add-ons: Extra posts, campaign management, monthly reporting.</p>
        </div>

        <!-- Website Design -->
        <div class="service-card">
            <h3>Website Design</h3>
            <p>Business websites, e-commerce stores, and landing pages designed to convert visitors into customers.</p>
            <h4>Our Process:</h4>
            <ol>
                <li>Discovery – Understanding your brand and goals</li>
                <li>Design – Crafting a premium user experience</li>
                <li>Launch – Deploying and optimizing your website</li>
            </ol>
        </div>

        <!-- Paid Ads -->
        <div class="service-card">
            <h3>Paid Advertising</h3>
            <p>Targeted campaigns that generate leads and sales. We optimize ads for maximum ROI.</p>
            <p>Platforms: Facebook, Instagram, Google, and LinkedIn.</p>
        </div>
    </div>
</section>

<footer>
    <p>&copy; 2026 Lesedi Light Co. | <a href="mailto:info@lesedilightco.com">info@lesedilightco.com</a> | <a href="https://wa.me/27600000000">WhatsApp</a></p>
</footer>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>About | Lesedi Light Co.</title>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="style.css">
</head>
<body>
<header class="container">
    <div class="logo">Lesedi Light Co.</div>
    <nav>
        <a href="index.html">Home</a>
        <a href="services.html">Services</a>
        <a href="about.html">About</a>
        <a href="contact.html">Contact</a>
    </nav>
</header>

<section>
    <div class="container">
        <h2>About Lesedi Light Co.</h2>
        <p>Lesedi Light Co. is a results-driven digital agency helping small and growing businesses amplify their online presence. We specialize in social media management, website design, and paid advertising strategies that convert.</p>

        <h3>Our Mission</h3>
        <p>To help businesses grow by delivering structured, strategic, and measurable digital marketing solutions.</p>

        <h3>Our Approach</h3>
        <p>We combine professional planning, consistent content delivery, and data-driven results to ensure every client achieves measurable growth.</p>

        <h3>Meet the Founder</h3>
        <p>Hi, I’m [Your Name], a digital strategist passionate about helping brands grow online. I founded Lesedi Light Co. to provide structured marketing systems that generate real results for businesses like yours.</p>
    </div>
</section>

<footer>
    <p>&copy; 2026 Lesedi Light Co. | <a href="mailto:info@lesedilightco.com">info@lesedilightco.com</a> | <a href="https://wa.me/27600000000">WhatsApp</a></p>
</footer>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contact | Lesedi Light Co.</title>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="style.css">
</head>
<body>
<header class="container">
    <div class="logo">Lesedi Light Co.</div>
    <nav>
        <a href="index.html">Home</a>
        <a href="services.html">Services</a>
        <a href="about.html">About</a>
        <a href="contact.html">Contact</a>
    </nav>
</header>

<section>
    <div class="container">
        <h2>Contact Us</h2>
        <p>Ready to take your brand to the next level? Reach out today!</p>

        <form action="#" method="POST" style="max-width:600px; margin:auto; display:flex; flex-direction:column; gap:15px;">
            <input type="text" name="name" placeholder="Full Name" required style="padding:12px; border-radius:5px; border:1px solid #ccc;">
            <input type="email" name="email" placeholder="Email Address" required style="padding:12px; border-radius:5px; border:1px solid #ccc;">
            <input type="text" name="business" placeholder="Business Name" style="padding:12px; border-radius:5px; border:1px solid #ccc;">
            <textarea name="message" placeholder="Your Message" rows="5" style="padding:12px; border-radius:5px; border:1px solid #ccc;"></textarea>
            <button type="submit" class="btn btn-primary">Send Message</button>
        </form>

        <p style="text-align:center; margin-top:20px;">Email: <a href="mailto:info@lesedilightco.com">info@lesedilightco.com</a> | WhatsApp: <a href="https://wa.me/27600000000">Chat Now</a></p>
    </div>
</section>

<footer>
    <p>&copy; 2026 Lesedi Light Co.</p>
</footer>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Free Guide | Lesedi Light Co.</title>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="style.css">
</head>
<body>
<header class="container">
    <div class="logo">Lesedi Light Co.</div>
    <nav>
        <a href="index.html">Home</a>
        <a href="services.html">Services</a>
        <a href="about.html">About</a>
        <a href="contact.html">Contact</a>
    </nav>
</header>

<section>
    <div class="container">
        <h2>Download Your Free Guide</h2>
        <p>Get “20 Social Media Content Ideas for Small Businesses” to start growing your online presence today!</p>

        <form action="#" method="POST" style="max-width:600px; margin:auto; display:flex; flex-direction:column; gap:15px;">
            <input type="text" name="name" placeholder="Full Name" required style="padding:12px; border-radius:5px; border:1px solid #ccc;">
            <input type="email" name="email" placeholder="Email Address" required style="padding:12px; border-radius:5px; border:1px solid #ccc;">
            <button type="submit" class="btn btn-primary">Download Now</button>
        </form>
        <p style="text-align:center; margin-top:20px;">No spam. Just high-value tips to grow your business.</p>
    </div>
</section>

<footer>
    <p>&copy; 2026 Lesedi Light Co.</p>
</footer>
</body>
</html>
