# Ex.07 Restaurant Website
## Date:

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
```

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Royal Spice | Administration</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- Header -->
    <header class="site-header">
        <a class="brand" href="index.html">
            <span class="brandmark">✦</span>
            <span>
                ROYAL <b>SPICE</b>
                <small>AUTHENTIC INDIAN CUISINE</small>
            </span>
        </a>
    </header>

    <!-- Navigation Bar -->
    <nav class="navbar">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a class="active" href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <!-- Main Content -->
    <main class="container">

        <!-- Page Heading -->
        <section class="page-heading">
            <p class="eyebrow">THE PEOPLE BEHIND THE EXPERIENCE</p>
            <h1>Our Administration</h1>
            <p>
                Meet the team committed to quality,
                service and hospitality.
            </p>
        </section>

        <!-- Team Grid -->
        <div class="team-grid">

            <!-- General Manager -->
            <article class="team-card">
                <img
                    src="https://images.unsplash.com/photo-15686024711227832951cc4c5?auto=format&fit=crop&w=600&q=80"
                    alt="Restaurant manager">

                <h3>Arun Kumar</h3>
                <p>General Manager</p>
            </article>

            <!-- Operations Manager -->
            <article class="team-card">
                <img
                    src="https://images.unsplash.com/photo-158048994476115a19d654956?auto=format&fit=crop&w=600&q=80"
                    alt="Operations manager">

                <h3>Priya Sharma</h3>
                <p>Operations Manager</p>
            </article>

            <!-- Head Chef -->
            <article class="team-card">
                <img
                    src="https://images.unsplash.com/photo-150064876779100dcc994a43e?auto=format&fit=crop&w=600&q=80"
                    alt="Head chef">

                <h3>Rahul Dev</h3>
                <p>Head Chef</p>
            </article>

            <!-- HR Manager -->
            <article class="team-card">
                <img
                    src="https://images.unsplash.com/photo-153452874177553994a69daeb?auto=format&fit=crop&w=600&q=80"
                    alt="HR manager">

                <h3>Ananya Rao</h3>
                <p>HR Manager</p>
            </article>

            <!-- Finance Manager -->
            <article class="team-card">
                <img
                    src="https://images.unsplash.com/photo-15070032111690a1dd7228f2d?auto=format&fit=crop&w=600&q=80"
                    alt="Finance manager">

                <h3>Vikram Singh</h3>
                <p>Finance Manager</p>
            </article>

            <!-- Customer Relations Manager -->
            <article class="team-card">
                <img
                    src="https://images.unsplash.com/photo-154400531394ddf0286df2?auto=format&fit=crop&w=600&q=80"
                    alt="Customer relations manager">

                <h3>Meera Nair</h3>
                <p>Customer Relations Manager</p>
            </article>

        </div>

    </main>

    <!-- Footer -->
    <footer class="footer">
        <p>
            © 2026 Royal Spice Restaurant · Designed by
            <strong>Mugilvannan S</strong>
        </p>
    </footer>

</body>
</html>

```
```

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Royal Spice | Contact Us</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- Header -->
    <header class="site-header">
        <a class="brand" href="index.html">
            <span class="brandmark">✦</span>
            <span>
                ROYAL <b>SPICE</b>
                <small>AUTHENTIC INDIAN CUISINE</small>
            </span>
        </a>
    </header>

    <!-- Navigation Bar -->
    <nav class="navbar">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a class="active" href="contact.html">Contact Us</a>
    </nav>

    <!-- Main Content -->
    <main class="container">

        <!-- Page Heading -->
        <section class="page-heading">
            <p class="eyebrow">WE WOULD LOVE TO HEAR FROM YOU</p>
            <h1>Contact Us</h1>
            <p>Visit us, call us or send us an email.</p>
        </section>

        <!-- Contact Layout -->
        <section class="contact-layout">

            <!-- Contact Information -->
            <div class="contact-panel">

                <h2>Get in Touch</h2>

                <div class="contact-item">
                    <span>⌖</span>
                    <div>
                        <h3>Address</h3>
                        <p>
                            12, Grand Spice Avenue,<br>
                            Anna Nagar, Chennai,
                            Tamil Nadu 600040, India
                        </p>
                    </div>
                </div>

                <div class="contact-item">
                    <span>☎</span>
                    <div>
                        <h3>Phone</h3>
                        <p>+91 98765 43210</p>
                    </div>
                </div>

                <div class="contact-item">
                    <span>✉</span>
                    <div>
                        <h3>Email</h3>
                        <p>hello@royalspice.example</p>
                    </div>
                </div>

                <div class="contact-item">
                    <span>◷</span>
                    <div>
                        <h3>Opening Hours</h3>
                        <p>
                            Monday – Sunday:
                            11:00 AM – 10:30 PM
                        </p>
                    </div>
                </div>

            </div>

            <!-- Contact Note -->
            <div class="contact-note">

                <h2>Come hungry. Leave happy.</h2>

                <p>
                    Whether you are planning a family lunch,
                    a casual dinner or a special celebration,
                    our team is ready to welcome you.
                </p>

                <div class="map-placeholder">
                    ROYAL SPICE
                    <br>
                    <small>Anna Nagar · Chennai</small>
                </div>

            </div>

        </section>

    </main>

    <!-- Footer -->
    <footer class="footer">
        <p>
            © 2026 Royal Spice Restaurant · Designed by
            <strong>Mugilvannan S</strong>
        </p>
    </footer>

</body>
</html>

```
```

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Royal Spice | Home</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- Header -->
    <header class="site-header">
        <a class="brand" href="index.html">
            <span class="brandmark">✦</span>
            <span>
                ROYAL <b>SPICE</b>
                <small>AUTHENTIC INDIAN CUISINE</small>
            </span>
        </a>
    </header>

    <!-- Navigation Bar -->
    <nav class="navbar">
        <a class="active" href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <!-- Main Content -->
    <main class="container">

        <!-- Hero Section -->
        <section class="hero">
            <div class="hero-content">

                <p class="eyebrow">A TASTE OF TRADITION</p>

                <h1>
                    Celebrate Flavours.<br>
                    Share Happiness.
                </h1>

                <p>
                    Discover authentic Indian recipes, freshly prepared
                    with aromatic spices and the finest ingredients.
                    Make every meal a royal experience.
                </p>

                <a class="button" href="menu.html">
                    EXPLORE OUR MENU
                </a>

            </div>
        </section>

        <!-- Home Cards Section -->
        <section class="home-cards">

            <!-- Special Menu -->
            <article class="feature-card">
                <h2>Our Special Menu</h2>

                <img
                    src="https://images.unsplash.com/photo-1565557623262-b51c2513a641?auto=format&fit=crop&w=900&q=85"
                    alt="Indian curry">

                <p>
                    Traditional favourites and chef's specials,
                    prepared fresh every day.
                </p>

                <a href="menu.html" class="text-link">
                    View all dishes →
                </a>
            </article>

            <!-- Restaurant -->
            <article class="feature-card">
                <h2>Gather Around</h2>

                <img
                    src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=900&q=85"
                    alt="Restaurant dining area">

                <p>
                    A warm, welcoming place for family dinners,
                    celebrations and friends.
                </p>

                <a href="contact.html" class="text-link">
                    Plan your visit →
                </a>
            </article>

            <!-- Team -->
            <article class="feature-card">
                <h2>Meet Our Team</h2>

                <img
                    src="https://images.unsplash.com/photo-1577219491135-ce391730fb2c?auto=format&fit=crop&w=900&q=85"
                    alt="Chef preparing food">

                <p>
                    Our passionate team brings care, creativity
                    and hospitality to your table.
                </p>

                <a href="administration.html" class="text-link">
                    Meet the team →
                </a>
            </article>

        </section>

        <!-- Welcome Section -->
        <section class="welcome">

            <h2>Welcome to Royal Spice</h2>

            <p>
                From comforting classics to celebratory feasts,
                every plate is made to bring people together.
                We believe great food begins with quality ingredients,
                careful preparation and a generous serving of hospitality.
            </p>

        </section>

    </main>

    <!-- Footer -->
    <footer class="footer">
        <p>
            © 2026 Royal Spice Restaurant · Designed by
            <strong>Mugilvannan S</strong>
        </p>
    </footer>

</body>
</html>

```
```

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Royal Spice | Menu</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- Header -->
    <header class="site-header">
        <a class="brand" href="index.html">
            <span class="brandmark">✦</span>
            <span>
                ROYAL <b>SPICE</b>
                <small>AUTHENTIC INDIAN CUISINE</small>
            </span>
        </a>
    </header>

    <!-- Navigation Bar -->
    <nav class="navbar">
        <a href="index.html">Home</a>
        <a class="active" href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <!-- Main Content -->
    <main class="container">

        <!-- Page Heading -->
        <section class="page-heading">
            <p class="eyebrow">FRESHLY PREPARED FOR YOU</p>
            <h1>Our Menu</h1>
            <p>Explore a selection of our most-loved dishes.</p>
        </section>

        <!-- Menu Grid -->
        <div class="menu-grid">

            <!-- Paneer Butter Masala -->
            <article class="food-card">
                <img src="https://images.unsplash.com/photo-1565557623262-b51c2513a641?auto=format&fit=crop&w=700&q=80"
                    alt="Paneer butter masala">
                <div>
                    <h3>Paneer Butter Masala</h3>
                    <p>Cottage cheese in a creamy tomato gravy.</p>
                    <b>₹240</b>
                </div>
            </article>

            <!-- Chicken Biryani -->
            <article class="food-card">
                <img src="https://images.unsplash.com/photo-1589302168068964664d93dc0?auto=format&fit=crop&w=700&q=80"
                    alt="Chicken biryani">
                <div>
                    <h3>Chicken Biryani</h3>
                    <p>Fragrant basmati rice with spiced chicken.</p>
                    <b>₹280</b>
                </div>
            </article>

            <!-- Butter Chicken -->
            <article class="food-card">
                <img src="https://images.unsplash.com/photo-16038945843735ac82b2ae398?auto=format&fit=crop&w=700&q=80"
                    alt="Butter chicken">
                <div>
                    <h3>Butter Chicken</h3>
                    <p>Tender chicken in a rich buttery sauce.</p>
                    <b>₹290</b>
                </div>
            </article>

            <!-- Masala Dosa -->
            <article class="food-card">
                <img src="https://images.unsplash.com/photo-1625944525533473f1a3d54e7?auto=format&fit=crop&w=700&q=80"
                    alt="Masala dosa">
                <div>
                    <h3>Masala Dosa</h3>
                    <p>Crisp dosa served with potato masala.</p>
                    <b>₹110</b>
                </div>
            </article>

            <!-- Chole Bhature -->
            <article class="food-card">
                <img src="https://images.unsplash.com/photo-1631452180519c014fe946bc7?auto=format&fit=crop&w=700&q=80"
                    alt="Chole bhature">
                <div>
                    <h3>Chole Bhature</h3>
                    <p>Spiced chickpeas with fluffy fried bread.</p>
                    <b>₹160</b>
                </div>
            </article>

            <!-- Tandoori Chicken -->
            <article class="food-card">
                <img src="https://images.unsplash.com/photo-15746538530275d3ac2f7e9a3?auto=format&fit=crop&w=700&q=80"
                    alt="Tandoori chicken">
                <div>
                    <h3>Tandoori Chicken</h3>
                    <p>Yoghurt-marinated chicken roasted in a tandoor.</p>
                    <b>₹320</b>
                </div>
            </article>

            <!-- Garden Veg Pizza -->
            <article class="food-card">
                <img src="https://images.unsplash.com/photo-1565299624946b28f40a0ae38?auto=format&fit=crop&w=700&q=80"
                    alt="Vegetable pizza">
                <div>
                    <h3>Garden Veg Pizza</h3>
                    <p>Cheese, garden vegetables and herbs.</p>
                    <b>₹220</b>
                </div>
            </article>

            <!-- Masala Pasta -->
            <article class="food-card">
                <img src="https://images.unsplash.com/photo-1555949963ff9fe0c870eb?auto=format&fit=crop&w=700&q=80"
                    alt="Pasta">
                <div>
                    <h3>Masala Pasta</h3>
                    <p>Pasta tossed in a lightly spiced sauce.</p>
                    <b>₹190</b>
                </div>
            </article>

            <!-- Classic Veg Burger -->
            <article class="food-card">
                <img src="https://images.unsplash.com/photo-156890134637523c9450c58cd?auto=format&fit=crop&w=700&q=80"
                    alt="Burger">
                <div>
                    <h3>Classic Veg Burger</h3>
                    <p>Vegetable patty, lettuce and house sauce.</p>
                    <b>₹150</b>
                </div>
            </article>

            <!-- Gulab Jamun -->
            <article class="food-card">
                <img src="https://images.unsplash.com/photo-15873141684853236d6710814?auto=format&fit=crop&w=700&q=80"
                    alt="Gulab jamun">
                <div>
                    <h3>Gulab Jamun</h3>
                    <p>Soft milk dumplings in cardamom syrup.</p>
                    <b>₹90</b>
                </div>
            </article>

            <!-- Vanilla Sundae -->
            <article class="food-card">
                <img src="https://images.unsplash.com/photo-14884771819466428a0291777?auto=format&fit=crop&w=700&q=80"
                    alt="Ice cream dessert">
                <div>
                    <h3>Vanilla Sundae</h3>
                    <p>Creamy vanilla ice cream with toppings.</p>
                    <b>₹120</b>
                </div>
            </article>

            <!-- Fresh Lime Cooler -->
            <article class="food-card">
                <img src="https://images.unsplash.com/photo-1546173159315724a31696?auto=format&fit=crop&w=700&q=80"
                    alt="Fresh lime drink">
                <div>
                    <h3>Fresh Lime Cooler</h3>
                    <p>Refreshing lime, mint and sparkling water.</p>
                    <b>₹80</b>
                </div>
            </article>

        </div>

    </main>

    <!-- Footer -->
    <footer class="footer">
        <p>
            © 2026 Royal Spice Restaurant · Designed by
            <strong>Mugilvannan S</strong>
        </p>
    </footer>

</body>
</html>


```
```

/* Global Settings */
* {
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    margin: 0;
    background: #f1f2ed;
    color: #202b25;
    font-family: Georgia, 'Times New Roman', serif;
    line-height: 1.6;
}

/* Header */
.site-header {
    height: 150px;
    display: flex;
    align-items: center;
    justify-content: center;
}

.brand {
    display: flex;
    align-items: center;
    gap: 17px;
    text-decoration: none;
    color: #244b3d;
    font-family: Georgia, serif;
    font-size: clamp(27px, 4vw, 43px);
    font-weight: bold;
    letter-spacing: 7px;
}

.brand b {
    color: #b87935;
}

.brand small {
    display: block;
    font: bold 10px Arial, sans-serif;
    letter-spacing: 3px;
    text-align: center;
    margin-top: 3px;
    color: #7a8c80;
}

.brandmark {
    font-size: 62px;
    color: #b87935;
    transform: rotate(-18deg);
}

/* Navigation */
.navbar {
    margin: 0 auto 38px;
    width: 91.5%;
    min-height: 62px;
    background: #253c32;
    border-radius: 20px;
    display: flex;
    align-items: center;
    justify-content: space-around;
    padding: 8px 15px;
    gap: 10px;
}

.navbar a {
    color: #fff;
    text-decoration: none;
    font: bold clamp(15px, 2vw, 23px) Arial, sans-serif;
    padding: 8px 13px;
    border-radius: 10px;
}

.navbar a:hover,
.navbar a.active {
    background: #b87935;
    color: #fff;
}

/* Container */
.container {
    width: 91.5%;
    max-width: 1400px;
    margin: 0 auto;
}

/* Hero Section */
.hero {
    min-height: 320px;
    border-radius: 22px;
    overflow: hidden;
    background:
        linear-gradient(
            90deg,
            rgba(17, 35, 27, .86),
            rgba(17, 35, 27, .22)
        ),
        url('https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&fit=crop&w=1800&q=90')
        center 48%/cover;
    display: flex;
    align-items: center;
    padding: 42px 5%;
    color: #fff;
}

.hero-content {
    max-width: 650px;
}

.eyebrow {
    font: bold 12px Arial, sans-serif;
    letter-spacing: 3px;
    color: #b87935;
}

.hero .eyebrow {
    color: #f1c88e;
}

.hero h1 {
    font-size: clamp(36px, 5vw, 58px);
    line-height: 1.08;
    margin: 10px 0 15px;
}

.hero p:not(.eyebrow) {
    font-size: 17px;
    max-width: 620px;
}

/* Button */
.button {
    display: inline-block;
    margin-top: 14px;
    background: #c18442;
    color: white;
    text-decoration: none;
    padding: 12px 22px;
    border-radius: 7px;
    font: bold 12px Arial, sans-serif;
    letter-spacing: 1px;
}

/* Home Cards */
.home-cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 22px;
    margin: 24px 0;
}

.feature-card {
    background: #f5e5d3;
    border-radius: 22px;
    padding: 24px 22px 26px;
    box-shadow: 0 5px 16px #263b3010;
}

.feature-card h2 {
    font-size: 27px;
    margin: 0 0 20px;
    color: #202b25;
}

.feature-card img {
    width: 100%;
    height: 190px;
    object-fit: cover;
    border-radius: 4px;
}

.feature-card p {
    margin: 12px 0;
}

.text-link {
    color: #285441;
    font-weight: bold;
    text-decoration: none;
}

/* Welcome Section */
.welcome {
    padding: 20px 4% 38px;
    text-align: center;
    max-width: 850px;
    margin: auto;
}

.welcome h2 {
    font-size: 30px;
    margin-bottom: 5px;
}

/* Page Heading */
.page-heading {
    text-align: center;
    padding: 14px 0 28px;
}

.page-heading h1 {
    font-size: 43px;
    margin: 0;
    color: #244b3d;
}

.page-heading p:last-child {
    margin: 4px 0;
    color: #647269;
}

/* Menu */
.menu-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    margin-bottom: 48px;
}

.food-card {
    background: #f5e5d3;
    border-radius: 15px;
    overflow: hidden;
    box-shadow: 0 5px 15px #263b3010;
}

.food-card img {
    width: 100%;
    height: 190px;
    object-fit: cover;
    display: block;
}

.food-card div {
    padding: 14px 18px 18px;
}

.food-card h3 {
    margin: 0 0 5px;
    font-size: 20px;
}

.food-card p {
    margin: 0 0 8px;
    color: #657168;
    font-size: 14px;
}

.food-card b {
    color: #a76528;
}

/* Team */
.team-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 22px;
    margin-bottom: 48px;
}

.team-card {
    text-align: center;
    background: #f5e5d3;
    border-radius: 16px;
    padding: 18px;
    box-shadow: 0 5px 15px #263b3010;
}

.team-card img {
    width: 100%;
    height: 230px;
    object-fit: cover;
    border-radius: 10px;
}

.team-card h3 {
    margin: 10px 0 0;
    font-size: 21px;
}

.team-card p {
    margin: 2px 0;
    color: #9a642f;
    font-weight: bold;
}

/* Contact */
.contact-layout {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 25px;
    margin: 0 0 50px;
}

.contact-panel,
.contact-note {
    background: #f5e5d3;
    border-radius: 18px;
    padding: 28px;
}

.contact-panel h2,
.contact-note h2 {
    font-size: 28px;
    margin: 0 0 20px;
}

.contact-item {
    display: flex;
    gap: 15px;
    margin: 18px 0;
}

.contact-item > span {
    font-size: 25px;
    color: #b87935;
    width: 28px;
}

.contact-item h3 {
    margin: 0;
    font-size: 17px;
}

.contact-item p {
    margin: 2px 0;
    color: #59665e;
}

/* Map */
.map-placeholder {
    margin-top: 25px;
    min-height: 155px;
    border-radius: 12px;
    background: linear-gradient(135deg, #d7dfd4, #b7c8b9);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    color: #294d3c;
    font: bold 20px Arial, sans-serif;
    letter-spacing: 2px;
    text-align: center;
}

.map-placeholder small {
    font-size: 12px;
    margin-top: 5px;
}

/* Footer */
.footer {
    margin-top: 25px;
    background: #253c32;
    color: #f6f1e8;
    text-align: center;
    padding: 19px 12px;
    font: 14px Arial, sans-serif;
}

.footer p {
    margin: 0;
}

.footer strong {
    color: #f1c88e;
}

/* Tablet Responsive */
@media (max-width: 800px) {

    .site-header {
        height: 120px;
    }

    .navbar {
        width: 94%;
        flex-wrap: wrap;
        border-radius: 14px;
        margin-bottom: 24px;
    }

    .navbar a {
        font-size: 15px;
        padding: 7px 9px;
    }

    .container {
        width: 94%;
    }

    .home-cards,
    .menu-grid,
    .team-grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .contact-layout {
        grid-template-columns: 1fr;
    }

    .hero {
        min-height: 300px;
    }
}

/* Mobile Responsive */
@media (max-width: 540px) {

    .brand {
        letter-spacing: 3px;
    }

    .brandmark {
        font-size: 45px;
    }

    .navbar {
        justify-content: center;
    }

    .navbar a {
        font-size: 13px;
    }

    .home-cards,
    .menu-grid,
    .team-grid {
        grid-template-columns: 1fr;
    }

    .feature-card img,
    .food-card img {
        height: 210px;
    }

    .hero {
        padding: 30px 7%;
    }

    .hero h1 {
        font-size: 37px;
    }

    .page-heading h1 {
        font-size: 35px;
    }

    .team-card img {
        height: 280px;
    }
}

```


## OUTPUT:


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
