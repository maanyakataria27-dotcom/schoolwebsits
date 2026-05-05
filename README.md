<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Saint Paul's</title>
    <style>
        * {margin:0;padding:0;box-sizing:border-box;}
        html {scroll-behavior:smooth;}
        body {font-family: Arial, Helvetica, sans-serif;background:#fff;color:#212121;}
        /* Header & Nav */
        header {background:#1976d2;color:#fff;padding:18px 0;box-shadow:0 2px 8px rgba(0,0,0,0.04);}
        .container {width:90%;max-width:1000px;margin:0 auto;}
        .header-content {display:flex;align-items:center;justify-content:space-between;}
        .school-name-loc {display:flex;flex-direction: column;}
        .school-name {
            font-size:1.8rem;font-weight:bold;letter-spacing:1px;
        }
        .school-location {font-size:1rem;color: #e3f2fd;}
        nav ul {list-style:none;display:flex;gap:28px;}
        nav ul li a {color:#fff;text-decoration:none;font-size:1.07rem;padding:6px 14px;
            border-radius:5px;transition:background 0.2s, color 0.2s;}
        nav ul li a:hover, nav ul li a.active {background-color:#1564b1;color:#ffeb3b;}
        @media (max-width:700px) {
            .header-content {flex-direction:column;align-items:flex-start;}
            nav ul {flex-direction: column;width:100%;gap:0;}
            nav ul li {width:100%;margin:3px 0;}
            nav ul li a {display:block;width:100%;}
        }

        section {padding:58px 0 40px 0;}
        h2 {color:#1976d2;margin-bottom:16px;font-size:2rem;}
        p {font-size:1.1rem;line-height:1.7;margin-bottom:12px;}

        /* Home Section */
        .home-banner {display:flex;flex-wrap:wrap;align-items:center;justify-content:center;}
        .welcome-message {flex:1;min-width:220px;}
        .home-image {flex:1;min-width:220px;padding:16px 0 0 36px;}
        .home-image img {max-width:300px;width:90%;border-radius:20px;box-shadow:0 6px 18px rgba(33,118,210,0.12);}
        .interact-btn {margin-top:16px;padding:10px 22px;background:#1976d2;border:none;border-radius:6px;color:#fff;
            font-size:1rem;cursor:pointer;transition:background 0.22s;}
        .interact-btn:hover {background:#1251a1;color:#ffd600;}
        .interactive-message {margin-top:18px;color:#1564b1;font-weight:bold;font-size:1.08rem;display:none;}

        /* About Section */
        .about-content {background:#f2f8fc;border-left:6px solid #1976d2;border-radius:6px;padding:28px 18px 18px 18px;margin-bottom:16px;}
        .about-location {font-weight:bold; color: #1976d2; margin-bottom:11px;}

        /* Courses Section */
        .courses-list {display:flex;flex-wrap:wrap;gap:24px;margin-top:20px;}
        .course-card {background:#e3f0fc;border-radius:8px;flex:1;min-width:190px;max-width:260px;
            padding:24px 18px 18px;box-shadow:0 1px 8px rgba(33, 118, 210, 0.06);transition:transform 0.19s;}
        .course-card:hover {transform:translateY(-5px) scale(1.04);box-shadow:0 4px 16px rgba(33, 118, 210, 0.13);}
        .course-card h3 {color:#1976d2;margin-bottom:7px;}
        .course-card p {color:#212121;font-size:1rem;}
        @media (max-width:800px) {
            .courses-list {flex-direction:column;max-width:480px;margin:0 auto;}
        }

        /* Contact Section */
        .contact-form-container {background:#f2f8fc;border-radius:8px;padding:28px 20px;max-width:400px;margin:0 auto;
            box-shadow:0 1px 10px rgba(25, 118, 210, 0.07);}
        .contact-form label {display:block;margin-bottom:6px;color:#1976d2;font-weight:bold;}
        .contact-form input, .contact-form textarea {
            width:100%;padding:9px 8px;border:1px solid #90caf9;border-radius:5px;font-size:1rem;margin-bottom:13px;
            transition:border-color 0.17s;}
        .contact-form input:focus, .contact-form textarea:focus {border-color:#1976d2;outline:none;}
        .contact-form textarea {resize:vertical;min-height:64px;}
        .contact-form .form-btn {background:#1976d2;color:#fff;border:none;padding:10px 0;width:100%;
            border-radius:6px;font-size:1.09rem;cursor:pointer;transition:background 0.18s;margin-top:3px;}
        .contact-form .form-btn:hover {background:#1251a1;color:#ffd600;}
        .form-error {color:#d32f2f;font-size:0.99rem;margin-bottom:10px;display:none;}

        /* Footer */
        footer {background:#1976d2;color:#fff;text-align:center;padding:20px 0;font-size:1rem;letter-spacing:0.2px;}

        @media (max-width:600px) {
            .home-banner {flex-direction:column;padding:0 8px;}
            .header-content, .container {width:98%;}
        }
    </style>
</head>
<body>
    <!-- Header: School Name, Location & Navigation -->
    <header>
        <div class="container header-content">
            <div class="school-name-loc">
                <div class="school-name">Saint Paul's</div>
                <div class="school-location">Kota, Rajasthan</div>
            </div>
            <nav>
                <ul>
                    <li><a href="#home" class="active">Home</a></li>
                    <li><a href="#about">About</a></li>
                    <li><a href="#courses">Courses</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Home Section -->
    <section id="home" class="container">
        <div class="home-banner">
            <div class="welcome-message">
                <h2>Welcome to Saint Paul's!</h2>
                <p>
                    We're dedicated to providing quality education in a caring environment.
                    Explore our courses and become a part of our learning community!
                </p>
                <button class="interact-btn" id="welcomeBtn">Click Me!</button>
                <div class="interactive-message" id="interactiveMsg">Welcome to our school!</div>
            </div>
            <div class="home-image">
                <!-- Free image from unsplash or similar; replace with your own if you want -->
                <img src="https://images.unsplash.com/photo-1503676382389-4809596d5290?auto=format&fit=crop&w=600&q=80" alt="School banner image">
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="container">
        <h2>About Us</h2>
        <div class="about-content">
            <div class="about-location">
                <span>&#x1F4CD;</span> Kota, Rajasthan
            </div>
            <p>
                Saint Paul's is committed to academic excellence and all-round development of students. 
                Our dedicated faculty and modern facilities create an inspiring atmosphere for growth, creativity, and lifelong learning.
            </p>
            <p>
                Our mission is to empower every student to reach their full potential in a safe, caring, and inclusive environment.
            </p>
        </div>
    </section>

    <!-- Courses Section -->
    <section id="courses" class="container">
        <h2>Our Courses</h2>
        <div class="courses-list">
            <div class="course-card">
                <h3>Mathematics</h3>
                <p>Dive deep into algebra, geometry, calculus, and more. Our math program builds strong analytical skills and problem-solving abilities.</p>
            </div>
            <div class="course-card">
                <h3>Science</h3>
                <p>Explore the wonders of Physics, Chemistry, and Biology through hands-on experiments and interactive learning approaches.</p>
            </div>
            <div class="course-card">
                <h3>Computer Studies</h3>
                <p>Learn the fundamentals of computing, coding, and digital literacy to prepare for the technology-driven future.</p>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="container">
        <h2>Contact Us</h2>
        <div class="contact-form-container">
            <!-- Error message placeholder -->
            <div class="form-error" id="formError"></div>
            <form class="contact-form" id="contactForm" autocomplete="off">
                <label for="name">Name<span style="color:#d32f2f">*</span></label>
                <input type="text" id="name" name="name" placeholder="Enter your name">

                <label for="email">Email<span style="color:#d32f2f">*</span></label>
                <input type="email" id="email" name="email" placeholder="Enter your email">

                <label for="message">Message<span style="color:#d32f2f">*</span></label>
                <textarea id="message" name="message" placeholder="Type your message"></textarea>

                <button type="submit" class="form-btn">Send Message</button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        &copy; 2026 Saint Paul's, Kota, Rajasthan. All rights reserved.
    </footer>

    <!-- JavaScript Section -->
    <script>
        // Responsive Nav: Highlight active section in menu
        const navLinks = document.querySelectorAll('nav ul li a');
        function setActiveLink() {
            let fromTop = window.scrollY + 80;
            navLinks.forEach(link => {
                const section = document.querySelector(link.getAttribute("href"));
                if (
                    section &&
                    section.offsetTop <= fromTop &&
                    section.offsetTop + section.offsetHeight > fromTop
                ) {
                    navLinks.forEach(l => l.classList.remove('active'));
                    link.classList.add('active');
                }
            });
        }
        window.addEventListener('scroll', setActiveLink);

        // Smooth menu scroll for older browsers
        navLinks.forEach(link => {
            link.addEventListener('click', function(e) {
                if (this.hash) {
                    e.preventDefault();
                    document.querySelector(this.hash).scrollIntoView({ behavior: 'smooth' });
                }
            });
        });

        // Interactive Home Button
        const welcomeBtn = document.getElementById('welcomeBtn');
        const interactiveMsg = document.getElementById('interactiveMsg');
        welcomeBtn.addEventListener('click', function() {
            interactiveMsg.style.display = 'block';
            setTimeout(() => {
                interactiveMsg.style.display = 'none';
            }, 2500);
        });

        // Contact Form Validation
        const contactForm = document.getElementById('contactForm');
        const formError = document.getElementById('formError');
        contactForm.addEventListener('submit', function(event) {
            event.preventDefault();
            const name = document.getElementById('name').value.trim();
            const email = document.getElementById('email').value.trim();
            const message = document.getElementById('message').value.trim();
            if (!name || !email || !message) {
                displayError("Please fill in all fields.");
                return;
            }
            if (!validateEmail(email)) {
                displayError("Please enter a valid email address.");
                return;
            }
            formError.style.display = 'none';
            contactForm.reset();
            alert("Thank you for contacting us! We will get back to you soon.");
        });
        function displayError(msg) {
            formError.textContent = msg;
            formError.style.display = 'block';
        }
        function validateEmail(email) {
            const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
            return re.test(String(email).toLowerCase());
        }
    </script>
</body>
</html>
