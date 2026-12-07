# Ex02 Commercial Website
## Date: 01-12-2026
## NAME: VARSHA SARATHI
## REG NO: 212223040233
## AIM
To create a commercial website using CSS Flexbox.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for Homepage, Products / Services, About Us, Contact Details and User Account.

### STEP 5
Include social media links at the footer with copyright information.

### STEP 6
Define global styles for fonts, colors, and layout.

### STEP 7
Style the header, navigation bar, and sections.

### STEP 8
Use Flexbox for layout design.

### STEP 9
Add hover effects and transitions for interactivity.

### STEP 10
Add Images and Media.

### STEP 11
Use optimized images for a professional look.

### STEP 12
Open the HTML file in a browser to check layout and functionality.

### STEP 13
Fix styling issues and refine content placement.

### STEP 14
Deploy the website.

### STEP 15
Upload to GitHub Pages for free hosting.

## PROGRAM
## index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CURL BRAT | Haircare Store</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- Navigation Bar -->
    <header>
        <nav class="navbar">
            <h1 class="logo">CURL BRAT<span>.</span></h1>

            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#products">Shop</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>

            <a href="#products" class="nav-btn">SHOP NOW</a>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-content">
            <p class="tagline">YOUR CURLS. YOUR RULES.</p>

            <h2>LET YOUR CURLS<br>
                MAKE A STATEMENT.</h2>

            <p>
                Embrace your natural texture with
                premium styling and haircare essentials.
            </p>

            <a href="#products" class="shop-btn">
                EXPLORE COLLECTION
            </a>
        </div>

        <div class="hero-image">
            <img src="https://images.unsplash.com/photo-1524504388940-b1c1722653e1?w=900"
                 alt="Haircare beauty model">
        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <p class="section-label">ABOUT CURL BRAT</p>
        <h2>GOOD HAIR. BAD ATTITUDE.</h2>
        <p>
            We believe every curl deserves attention.
            Discover styling essentials designed to
            enhance definition, hydration and confidence.
        </p>
    </section>

    <!-- Products Section -->
    <section class="products" id="products">

        <div class="section-heading">
            <p class="section-label">THE COLLECTION</p>
            <h2>OUR BEST SELLERS</h2>
        </div>

        <div class="product-container">

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1608248543803-ba4f8c70ae0b?w=600"
                     alt="Haircare product">

                <h3>SET MODE FOAM</h3>
                <p>Lightweight curl-setting foam</p>
                <h4>₹499</h4>
                <button>ADD TO CART</button>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1601049541289-9b1b7bbbfe19?w=600"
                     alt="Haircare bottle">

                <h3>CURL DEFINER</h3>
                <p>Define and enhance your curls</p>
                <h4>₹399</h4>
                <button>ADD TO CART</button>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1608571423902-eed4a5ad8108?w=600"
                     alt="Haircare essentials">

                <h3>HYDRATION MIST</h3>
                <p>Refresh and hydrate your hair</p>
                <h4>₹349</h4>
                <button>ADD TO CART</button>
            </div>

        </div>
    </section>

    <!-- Promotional Section -->
    <section class="offer">
        <p>THE CURL REVOLUTION STARTS HERE</p>
        <h2>BE BOLD. BE DIFFERENT. BE CURLY.</h2>
        <a href="#products">SHOP THE COLLECTION</a>
    </section>

    <!-- Footer -->
    <footer id="contact">

        <div class="footer-content">
            <div>
                <h2 class="logo">CURL BRAT<span>.</span></h2>
                <p>Made for curls. Built for confidence.</p>
            </div>

            <div>
                <h3>QUICK LINKS</h3>
                <p><a href="#home">Home</a></p>
                <p><a href="#products">Shop</a></p>
                <p><a href="#about">About Us</a></p>
            </div>

            <div>
                <h3>CONTACT</h3>
                <p>Email: hello@curlbrat.com</p>
                <p>Instagram: @curlbrat</p>
            </div>
        </div>

        <div class="student-details">
            <p>Name: YOUR NAME</p>
            <p>Register Number: YOUR REGISTER NUMBER</p>
        </div>

        <p class="copyright">
            © 2026 CURL BRAT. All Rights Reserved.
        </p>

    </footer>

</body>
</html>

```
## style.css
```

/* General Styling */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
    scroll-behavior: smooth;
}

body {
    background-color: #080808;
    color: white;
}

/* Navigation Bar - Flexbox */
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 25px 8%;
    background-color: #111;
}

.logo {
    font-size: 28px;
    letter-spacing: 2px;
}

.logo span {
    color: #aaa;
}

.nav-links {
    display: flex;
    list-style: none;
    gap: 35px;
}

.nav-links a,
.footer-content a {
    text-decoration: none;
    color: #ccc;
}

.nav-links a:hover {
    color: white;
}

.nav-btn {
    background: white;
    color: black;
    padding: 12px 22px;
    text-decoration: none;
    font-size: 12px;
    font-weight: bold;
}

/* Hero Section - Flexbox */
.hero {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 40px;
    padding: 65px 8%;
    min-height: 520px;
}

.hero-content {
    flex: 1;
}

.tagline,
.section-label {
    color: #aaa;
    letter-spacing: 4px;
    font-size: 12px;
    margin-bottom: 20px;
}

.hero h2 {
    font-size: clamp(36px, 5vw, 65px);
    line-height: 1.15;
    margin-bottom: 20px;
}

.hero-content p {
    color: #aaa;
    line-height: 1.8;
    margin-bottom: 25px;
}

.shop-btn {
    display: inline-block;
    padding: 15px 25px;
    background: white;
    color: black;
    text-decoration: none;
    font-size: 12px;
    font-weight: bold;
}

.hero-image {
    flex: 1;
}

.hero-image img {
    width: 100%;
    height: 400px;
    object-fit: cover;
    border-radius: 5px;
}

/* About Section */
.about {
    text-align: center;
    padding: 70px 10%;
    background: #151515;
}

.about h2 {
    font-size: 32px;
    margin-bottom: 20px;
}

.about > p:last-child {
    color: #aaa;
    line-height: 1.8;
}

/* Products Section */
.products {
    padding: 80px 8%;
}

.section-heading {
    text-align: center;
    margin-bottom: 40px;
}

.section-heading h2 {
    font-size: 35px;
}

/* Product Cards - Flexbox */
.product-container {
    display: flex;
    justify-content: center;
    align-items: stretch;
    gap: 30px;
    flex-wrap: wrap;
}

.product-card {
    flex: 1 1 250px;
    max-width: 350px;
    background: #171717;
    padding: 20px;
    text-align: center;
    border: 1px solid #333;
    transition: transform 0.3s;
}

.product-card:hover {
    transform: translateY(-8px);
}

.product-card img {
    width: 100%;
    height: 240px;
    object-fit: cover;
    margin-bottom: 20px;
}

.product-card h3 {
    font-size: 18px;
    margin-bottom: 12px;
}

.product-card p {
    color: #aaa;
    font-size: 14px;
    margin-bottom: 15px;
}

.product-card h4 {
    font-size: 20px;
    margin-bottom: 18px;
}

.product-card button {
    width: 100%;
    padding: 13px;
    border: none;
    background: white;
    color: black;
    font-weight: bold;
    cursor: pointer;
}

.product-card button:hover {
    background: #aaa;
}

/* Promotional Section */
.offer {
    text-align: center;
    background: #222;
    padding: 65px 20px;
}

.offer p {
    color: #aaa;
    letter-spacing: 3px;
    font-size: 12px;
}

.offer h2 {
    margin: 20px 0 30px;
    font-size: 30px;
}

.offer a {
    display: inline-block;
    padding: 14px 25px;
    background: white;
    color: black;
    text-decoration: none;
    font-weight: bold;
    font-size: 12px;
}

/* Footer - Flexbox */
footer {
    background: #050505;
    padding: 50px 8% 20px;
}

.footer-content {
    display: flex;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 35px;
    padding-bottom: 35px;
}

.footer-content h3 {
    margin-bottom: 18px;
}

.footer-content p {
    color: #aaa;
    margin-bottom: 12px;
    font-size: 14px;
}

.student-details {
    border-top: 1px solid #333;
    padding: 20px 0;
    display: flex;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 10px;
    color: #ccc;
    font-size: 13px;
}

.copyright {
    text-align: center;
    border-top: 1px solid #333;
    padding-top: 20px;
    color: #777;
    font-size: 12px;
}

/* Responsive Design */
@media (max-width: 768px) {

    .navbar {
        flex-direction: column;
        gap: 20px;
    }

    .nav-links {
        flex-wrap: wrap;
        justify-content: center;
        gap: 20px;
    }

    .hero {
        flex-direction: column;
        text-align: center;
    }

    .hero-image img {
        height: 300px;
    }

    .product-container {
        flex-direction: column;
        align-items: center;
    }

    .product-card {
        width: 100%;
    }

    .footer-content {
        flex-direction: column;
    }

    .student-details {
        flex-direction: column;
    }

    .offer h2 {
        font-size: 23px;
    }
}

```

## OUTPUT
<img width="948" height="473" alt="image" src="https://github.com/user-attachments/assets/e24ae725-ab9d-4f7f-b373-523c0cba0efd" />

<img width="947" height="471" alt="image" src="https://github.com/user-attachments/assets/0c9e90fe-9ffc-4bfb-ba6e-0ec8c856b7f2" />

<img width="939" height="465" alt="image" src="https://github.com/user-attachments/assets/e3b425a0-9303-4112-a1e4-d0a2ab099d01" />

<img width="941" height="464" alt="image" src="https://github.com/user-attachments/assets/c7d8210a-6312-4140-a2a5-2d9549100e81" />

## RESULT
The program for creating commercial website using CSS Flexbox is executed successfully.
