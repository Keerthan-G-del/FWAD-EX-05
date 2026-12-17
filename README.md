Ex.05 Complex Problem: Restaurant Website

AIM:

To develop a static Restaurant website to display the food items and services provided by them.

DESIGN STEPS:

Step 1:
Requirement collection.

Step 2:
Creating the layout using HTML and CSS.

Step 3:
Updating the sample content.

Step 4:
Choose the appropriate style and color scheme.

Step 5:
Validate the layout in various browsers.

Step 6:
Validate the HTML code.

Step 7:
Publish the website in Localhost.

PROGRAM:
~~~~

<!DOCTYPE html>
<html>
<head>
    <title>Food Corner Restaurant</title>

    <style>
        body {
            font-family: Arial;
            background-color: #fff3e0;
            margin: 0;
        }

        header {
            background-color: brown;
            color: white;
            text-align: center;
            padding: 20px;
        }

        nav {
            background-color: black;
            text-align: center;
            padding: 12px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 20px;
        }

        h2 {
            color: brown;
            text-align: center;
        }

        .menu {
            display: flex;
            justify-content: center;
            gap: 20px;
            padding: 20px;
        }

        .item {
            background-color: white;
            border: 2px solid brown;
            padding: 15px;
            text-align: center;
            width: 180px;
        }

        .item img {
            width: 150px;
            height: 120px;
        }

        .services {
            text-align: center;
            background-color: #ffe0b2;
            padding: 20px;
        }

        footer {
            background-color: brown;
            color: white;
            text-align: center;
            padding: 10px;
        }
    </style>
</head>

<body>

    <header>
        <h1>FOOD CORNER RESTAURANT</h1>
        <p>Delicious Food at Affordable Prices</p>
    </header>

    <nav>
        <a href="#home">Home</a>
        <a href="#menu">Menu</a>
        <a href="#services">Services</a>
        <a href="#contact">Contact</a>
    </nav>

    <section id="home">
        <h2>Welcome to Food Corner</h2>
        <p align="center">
            We provide tasty and quality food for everyone.
        </p>
    </section>

    <section id="menu">
        <h2>Our Food Menu</h2>

        <div class="menu">

            <div class="item">
                <img src="https://placehold.co/150x120?text=Pizza">
                <h3>Pizza</h3>
                <p>Price: Rs.150</p>
            </div>

            <div class="item">
                <img src="https://placehold.co/150x120?text=Burger">
                <h3>Burger</h3>
                <p>Price: Rs.100</p>
            </div>

            <div class="item">
                <img src="https://placehold.co/150x120?text=Biryani">
                <h3>Biryani</h3>
                <p>Price: Rs.180</p>
            </div>

        </div>
    </section>

    <section id="services" class="services">
        <h2>Our Services</h2>
        <p>1. Dine-in Service</p>
        <p>2. Online Food Ordering</p>
        <p>3. Home Delivery</p>
        <p>4. Party and Event Catering</p>
    </section>

    <section id="contact">
        <h2>Contact Us</h2>
        <p align="center">Phone: 9876543210</p>
        <p align="center">Email: foodcorner@gmail.com</p>
        <p align="center">Address: Chennai, Tamil Nadu</p>
    </section>

    <footer>
        <p>Copyright © 2026 Food Corner Restaurant</p>
    </footer>

</body>
</html>

~~~~

OUTPUT:
<img width="1782" height="788" alt="Screenshot 2026-12-17 224742" src="https://github.com/user-attachments/assets/d1689a52-5942-47c3-b104-139dc9691edd" />

RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
