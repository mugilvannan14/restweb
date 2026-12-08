# Ex.05 Restaurant Website
## Date:27/11/2026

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
<title>Royal Spice | Authentic Indian Cuisine</title>

<style>

/* GENERAL */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    background: #f3f3ed;
    color: #203b30;
    font-family: Georgia, serif;
}

/* HEADER */

header {
    text-align: center;
    padding: 25px 10px;
}

.logo {
    font-size: 48px;
    font-weight: bold;
    letter-spacing: 6px;
    color: #204536;
}

.logo span {
    color: #b77b36;
}

.tagline {
    font-family: Arial, sans-serif;
    letter-spacing: 4px;
    font-size: 12px;
    margin-top: 8px;
    color: #65746c;
}

/* NAVIGATION */

nav {
    background: #203d32;
    margin: 15px 3%;
    padding: 15px;
    border-radius: 23px;
    display: flex;
    justify-content: space-around;
    align-items: center;
    flex-wrap: wrap;
    gap: 10px;
}

nav a {
    color: white;
    text-decoration: none;
    font-family: Arial, sans-serif;
    font-size: 20px;
    font-weight: bold;
    padding: 12px 18px;
    border-radius: 12px;
    transition: 0.3s;
}

nav a:hover {
    background: #b77b36;
}

/* COMMON SECTION */

section {
    padding: 65px 4%;
    text-align: center;
}

.small-title {
    color: #b77b36;
    letter-spacing: 4px;
    font-size: 14px;
    font-family: Arial, sans-serif;
    font-weight: bold;
}

h1 {
    font-size: 48px;
    margin: 25px 0 15px;
    color: #24503e;
}

.subtitle {
    color: #69766e;
    font-size: 18px;
    line-height: 1.7;
}

/* HOME */

#home {
    min-height: 450px;
    display: flex;
    align-items: center;
    justify-content: center;
    background:
    linear-gradient(rgba(22,48,36,0.72),
    rgba(22,48,36,0.72)),
    url("https://images.unsplash.com/photo-1546833999-b9f581a1996d?w=1600");
    background-size: cover;
    background-position: center;
    color: white;
    margin: 25px 3%;
    border-radius: 20px;
}

.home-content {
    max-width: 750px;
    padding: 30px;
}

.home-content h1 {
    color: white;
    font-size: 55px;
}

.home-content p {
    font-size: 19px;
    line-height: 1.8;
}

.gold-btn {
    display: inline-block;
    margin-top: 25px;
    background: #b77b36;
    color: white;
    padding: 14px 30px;
    text-decoration: none;
    border-radius: 10px;
    font-family: Arial, sans-serif;
    font-weight: bold;
}

.gold-btn:hover {
    background: #925d25;
}

/* MENU */

.menu-category {
    margin-top: 55px;
    text-align: left;
}

.category-title {
    color: #24503e;
    font-size: 32px;
    border-left: 5px solid #b77b36;
    padding-left: 15px;
    margin-bottom: 25px;
}

.menu-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
}

.food-card {
    background: #f7e7d5;
    border-radius: 18px;
    overflow: hidden;
    text-align: left;
    box-shadow: 0 5px 18px rgba(0,0,0,0.05);
    transition: 0.3s;
}

.food-card:hover {
    transform: translateY(-7px);
}

.food-card img {
    width: 100%;
    height: 230px;
    object-fit: cover;
}

.food-info {
    padding: 22px;
}

.food-info h2 {
    font-size: 24px;
    margin-bottom: 12px;
    color: #203b30;
}

.food-info p {
    color: #69766e;
    line-height: 1.6;
}

.price {
    display: block;
    color: #a36c2f;
    font-weight: bold;
    font-size: 20px;
    margin-top: 15px;
}

/* ADMINISTRATION */

.admin-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    margin-top: 45px;
}

.admin-card {
    background: #f7e7d5;
    border-radius: 18px;
    padding: 25px;
    transition: 0.3s;
}

.admin-card:hover {
    transform: translateY(-6px);
}

.admin-card img {
    width: 125px;
    height: 125px;
    border-radius: 50%;
    object-fit: cover;
    border: 4px solid #b77b36;
    margin-bottom: 15px;
}

.admin-card h2 {
    color: #203b30;
    font-size: 23px;
    margin-bottom: 10px;
}

.admin-card p {
    color: #a36c2f;
    font-weight: bold;
}

/* CONTACT */

.contact-container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 30px;
    margin-top: 45px;
    text-align: left;
}

.contact-box {
    background: #f7e7d5;
    padding: 35px;
    border-radius: 18px;
}

.contact-box h2 {
    font-size: 30px;
    margin-bottom: 25px;
}

.contact-box p {
    font-size: 17px;
    line-height: 2;
    color: #65746c;
}

.contact-box strong {
    color: #203b30;
}

.contact-box input,
.contact-box textarea {
    width: 100%;
    padding: 14px;
    margin: 10px 0;
    border: 1px solid #d6c4ac;
    border-radius: 8px;
    background: #fffaf3;
    font-size: 15px;
    font-family: Arial, sans-serif;
}

.contact-box button {
    border: none;
    cursor: pointer;
    background: #b77b36;
    color: white;
    padding: 14px 30px;
    border-radius: 8px;
    font-size: 16px;
    font-weight: bold;
}

.contact-box button:hover {
    background: #925d25;
}

/* FOOTER */

footer {
    background: #203d32;
    color: white;
    text-align: center;
    padding: 30px;
    margin-top: 40px;
    line-height: 2;
}

/* RESPONSIVE */

@media(max-width: 850px) {
    .menu-container,
    .admin-container {
        grid-template-columns: repeat(2, 1fr);
    }

    .contact-container {
        grid-template-columns: 1fr;
    }

    h1 {
        font-size: 38px;
    }
}

@media(max-width: 550px) {
    .logo {
        font-size: 30px;
        letter-spacing: 3px;
    }

    nav {
        flex-direction: column;
    }

    nav a {
        font-size: 17px;
    }

    .menu-container,
    .admin-container {
        grid-template-columns: 1fr;
    }

    .home-content h1 {
        font-size: 38px;
    }

    section {
        padding: 45px 5%;
    }
}

</style>
</head>

<body>

<!-- HEADER -->

<header>
    <div class="logo">✦ ROYAL <span>SPICE</span></div>
    <div class="tagline">AUTHENTIC INDIAN CUISINE</div>
</header>

<!-- NAVIGATION -->

<nav>
    <a href="#home">Home</a>
    <a href="#menu">Menu</a>
    <a href="#administration">Administration</a>
    <a href="#contact">Contact Us</a>
</nav>

<!-- HOME -->

<section id="home">

    <div class="home-content">

        <p class="small-title">WELCOME TO ROYAL SPICE</p>

        <h1>Experience the Taste of India</h1>

        <p>
            Discover the authentic flavours of Indian cuisine.
            Enjoy delicious food, traditional recipes and
            unforgettable hospitality with your family and friends.
        </p>

        <a href="#menu" class="gold-btn">Explore Our Menu</a>

    </div>

</section>

<!-- MENU -->

<section id="menu">

    <p class="small-title">FRESHLY PREPARED FOR YOU</p>
    <h1>Our Menu</h1>

    <p class="subtitle">
        Explore a selection of our most-loved dishes.
    </p>

    <!-- CATEGORY 1: STARTERS -->

    <div class="menu-category">

        <h2 class="category-title">Starters</h2>

        <div class="menu-container">

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?w=700" alt="Veg Samosa">
                <div class="food-info">
                    <h2>Veg Samosa</h2>
                    <p>Crispy pastry filled with spiced potatoes.</p>
                    <span class="price">₹50</span>
                </div>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1567188040759-fb8a883dc6d8?w=700" alt="Paneer Tikka">
                <div class="food-info">
                    <h2>Paneer Tikka</h2>
                    <p>Grilled paneer with Indian spices.</p>
                    <span class="price">₹180</span>
                </div>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1626777552726-4a6b54c97e46?w=700" alt="Onion Pakora">
                <div class="food-info">
                    <h2>Onion Pakora</h2>
                    <p>Crispy onion fritters with spices.</p>
                    <span class="price">₹90</span>
                </div>
            </div>

        </div>
    </div>

    <!-- CATEGORY 2: MAIN COURSE -->

    <div class="menu-category">

        <h2 class="category-title">Main Course</h2>

        <div class="menu-container">

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1589302168068-964664d93dc0?w=700" alt="Chicken Biryani">
                <div class="food-info">
                    <h2>Chicken Biryani</h2>
                    <p>Traditional aromatic chicken biryani with basmati rice.</p>
                    <span class="price">₹250</span>
                </div>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?w=700" alt="Butter Chicken">
                <div class="food-info">
                    <h2>Butter Chicken</h2>
                    <p>Tender chicken in a rich buttery sauce.</p>
                    <span class="price">₹280</span>
                </div>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1631452180519-c014fe946bc7?w=700" alt="Paneer Butter Masala">
                <div class="food-info">
                    <h2>Paneer Butter Masala</h2>
                    <p>Cottage cheese in creamy tomato gravy.</p>
                    <span class="price">₹220</span>
                </div>
            </div>

        </div>
    </div>

    <!-- CATEGORY 3: INDIAN BREADS -->

    <div class="menu-category">

        <h2 class="category-title">Indian Breads</h2>

        <div class="menu-container">

            <div class="food-card">
                <img src="https://tse4.mm.bing.net/th/id/OIP.AEPyDAyuObOdXvjiSWB1xgHaJ1?r=0&w=928&h=1232&rs=1&pid=ImgDetMain&o=7&rm=3" alt="Butter Naan">
                <div class="food-info">
                    <h2>Butter Naan</h2>
                    <p>Soft Indian bread topped with butter.</p>
                    <span class="price">₹60</span>
                </div>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1626074353765-517a681e40be?w=700" alt="Tandoori Roti">
                <div class="food-info">
                    <h2>Tandoori Roti</h2>
                    <p>Traditional whole wheat bread.</p>
                    <span class="price">₹40</span>
                </div>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1589301760014-d929f3979dbc?w=700" alt="Parotta">
                <div class="food-info">
                    <h2>Parotta</h2>
                    <p>Flaky and layered Indian flatbread.</p>
                    <span class="price">₹50</span>
                </div>
            </div>

        </div>
    </div>

    <!-- CATEGORY 4: DESSERTS -->

    <div class="menu-category">

        <h2 class="category-title">Desserts</h2>

        <div class="menu-container">

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587?w=700" alt="Chocolate Cake">
                <div class="food-info">
                    <h2>Chocolate Cake</h2>
                    <p>Rich and delicious chocolate dessert.</p>
                    <span class="price">₹120</span>
                </div>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1563805042-7684c019e1cb?w=700" alt="Ice Cream">
                <div class="food-info">
                    <h2>Ice Cream</h2>
                    <p>Delicious and creamy ice cream.</p>
                    <span class="price">₹90</span>
                </div>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1488477181946-6428a0291777?w=700" alt="Fruit Dessert">
                <div class="food-info">
                    <h2>Fruit Dessert</h2>
                    <p>Fresh fruits with a sweet creamy topping.</p>
                    <span class="price">₹110</span>
                </div>
            </div>

        </div>
    </div>

</section>

<!-- ADMINISTRATION -->

<section id="administration">

    <p class="small-title">THE PEOPLE BEHIND THE EXPERIENCE</p>

    <h1>Our Administration</h1>

    <p class="subtitle">
        Meet the team committed to quality, service and hospitality.
    </p>

    <div class="admin-container">

        <div class="admin-card">
            <img src="https://images.unsplash.com/photo-1560250097-0b93528c311a?w=300" alt="Restaurant manager">
            <h2>Arun Kumar</h2>
            <p>General Manager</p>
        </div>

        <div class="admin-card">
            <img src="https://images.unsplash.com/photo-1580489944761-15a19d654956?w=300" alt="Operations manager">
            <h2>Priya Sharma</h2>
            <p>Operations Manager</p>
        </div>

        <div class="admin-card">
            <img src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e?w=300" alt="Head chef">
            <h2>Rahul Dev</h2>
            <p>Head Chef</p>
        </div>

        <div class="admin-card">
            <img src="https://images.unsplash.com/photo-1544005313-94ddf0286df2?w=300" alt="HR manager">
            <h2>Ananya Rao</h2>
            <p>HR Manager</p>
        </div>

        <div class="admin-card">
            <img src="https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?w=300" alt="Finance manager">
            <h2>Vikram Singh</h2>
            <p>Finance Manager</p>
        </div>

        <div class="admin-card">
            <img src="https://images.unsplash.com/photo-1551836022-d5d88e9218df?w=300" alt="Customer relations manager">
            <h2>Meera Nair</h2>
            <p>Customer Relations Manager</p>
        </div>

    </div>

</section>

<!-- CONTACT -->

<section id="contact">

    <p class="small-title">WE WOULD LOVE TO HEAR FROM YOU</p>

    <h1>Contact Us</h1>

    <p class="subtitle">
        Visit us, call us or send us an email.
    </p>

    <div class="contact-container">

        <div class="contact-box">

            <h2>Get in Touch</h2>

            <p>
                <strong>⌖ Address</strong><br>
                12, Grand Spice Avenue,<br>
                Anna Nagar, Chennai,<br>
                Tamil Nadu 600040, India
            </p>

            <br>

            <p>
                <strong>☎ Phone</strong><br>
                +91 98765 43210
            </p>

            <br>

            <p>
                <strong>✉ Email</strong><br>
                royalspice@example.com
            </p>

            <br>

            <p>
                <strong>Opening Hours</strong><br>
                Monday – Sunday<br>
                11:00 AM – 10:30 PM
            </p>

        </div>

        <div class="contact-box">

            <h2>Come hungry. Leave happy.</h2>

            <p>
                Whether you are planning a family lunch,
                a casual dinner or a special celebration,
                our team is ready to welcome you.
            </p>

            <br>

            <form onsubmit="sendMessage(event)">

                <input type="text" placeholder="Your Name" required>

                <input type="email" placeholder="Your Email" required>

                <input type="tel" placeholder="Phone Number" required>

                <textarea rows="5" placeholder="Your Message" required></textarea>

                <button type="submit">Send Message</button>

            </form>

        </div>

    </div>

</section>

<!-- FOOTER -->

<footer>

    <h2>✦ ROYAL SPICE</h2>

    <p>Authentic Indian Cuisine</p>

    <p>© 2026 Royal Spice. All Rights Reserved.</p>

</footer>

<!-- JAVASCRIPT -->

<script>

function sendMessage(event) {
    event.preventDefault();

    alert("Thank you! Your message has been received.");

    event.target.reset();
}

</script>

</body>
</html>

```
   


## OUTPUT:
<img width="1912" height="876" alt="Screenshot 2026-12-08 110843" src="https://github.com/user-attachments/assets/45b490e1-c523-4fb8-923a-4aea44f8eb8e" />
<img width="1908" height="902" alt="Screenshot 2026-12-08 110927" src="https://github.com/user-attachments/assets/c70c0e22-7f36-4327-ba49-9086aef034cd" />
<img width="1887" height="847" alt="Screenshot 2026-12-08 110948" src="https://github.com/user-attachments/assets/d70dcfdd-a9b2-42a5-a80c-714f525148f2" />
<img width="1886" height="902" alt="Screenshot 2026-12-08 111006" src="https://github.com/user-attachments/assets/7c9c9dc8-204b-4b99-bdab-0260aea66cfe" />


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
