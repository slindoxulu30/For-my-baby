# For-my-baby
A little website made with love❤️

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>For Mama❤️</title>

    <style>

        /* GENERAL STYLING */

        * {
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            margin: 0;
            background-color: #FADADD;
            font-family: Georgia, serif;
            color: #754451;
        }

        /* NAVIGATION BAR */

        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            padding: 20px 40px;
            background-color: #FFF0F5;
            box-shadow: 0 3px 10px rgba(117, 68, 81, 0.1);
        }

        .navbar h2 {
            color: #C75B7A;
            margin: 0;
        }

        .navbar a {
            text-decoration: none;
            color: #754451;
            margin: 10px;
            font-size: 16px;
        }

        .navbar a:hover {
            color: #C75B7A;
        }

        /* HOMEPAGE */

        #home {
            text-align: center;
            padding: 100px 20px;
        }

        #home h1 {
            color: #C75B7A;
            font-size: 45px;
        }

        #home p {
            font-size: 18px;
        }

        /* BUTTON */

        button {
            display: block;
            margin: 30px auto;
            background-color: #C75B7A;
            color: white;
            border: none;
            border-radius: 30px;
            padding: 15px 30px;
            font-size: 16px;
            cursor: pointer;
            transition: 0.3s;
        }

        button:hover {
            background-color: #A94363;
            transform: scale(1.05);
        }

        /* SURPRISE MESSAGE */

        #surprise {
            display: none;
            background-color: #FFF0F5;
            max-width: 500px;
            margin: 30px auto;
            padding: 25px;
            border-radius: 20px;
            box-shadow: 0 5px 15px rgba(117, 68, 81, 0.15);
        }

        #surprise h2 {
            color: #C75B7A;
        }

        /* LOVE LETTER */

        .letter-section {
            padding: 60px 20px;
            text-align: center;
        }

        .letter-section h2 {
            color: #C75B7A;
            font-size: 32px;
        }

        .letter-card {
            background-color: #FFF0F5;
            max-width: 600px;
            margin: 30px auto;
            padding: 35px;
            border-radius: 20px;
            box-shadow: 0 5px 15px rgba(117, 68, 81, 0.15);
            text-align: left;
            line-height: 1.8;
        }

        /* REASONS I LOVE YOU */

        .extra-section {
            text-align: center;
            padding: 60px 20px;
        }

        .extra-section h2 {
            color: #C75B7A;
            font-size: 32px;
        }

        .reasons-container {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            max-width: 1000px;
            margin: 35px auto;
        }

        .reason-card {
            background-color: #FFF0F5;
            padding: 25px;
            border-radius: 18px;
            box-shadow: 0 5px 15px rgba(117, 68, 81, 0.12);
            transition: 0.3s;
        }

        .reason-card:hover {
            transform: translateY(-5px);
        }

        .reason-card h3 {
            color: #C75B7A;
        }

        /* PHOTO GALLERY */

        .memories-section {
            text-align: center;
            padding: 60px 20px;
        }

        .memories-section h2 {
            color: #C75B7A;
            font-size: 32px;
        }

        .gallery {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 25px;
            max-width: 1000px;
            margin: 35px auto;
        }

        .photo-card {
            background-color: #FFF0F5;
            padding: 15px;
            border-radius: 18px;
            box-shadow: 0 5px 15px rgba(117, 68, 81, 0.15);
            transition: 0.3s;
        }

        .photo-card:hover {
            transform: translateY(-5px);
        }

        .photo-card img {
            width: 100%;
            height: 250px;
            object-fit: cover;
            border-radius: 12px;
        }

        .photo-card h3 {
            color: #C75B7A;
            font-size: 18px;
        }

        /* FOOTER */

        footer {
            background-color: #FFF0F5;
            text-align: center;
            padding: 25px;
            color: #754451;
            margin-top: 40px;
        }

        /* MOBILE RESPONSIVENESS */

        @media (max-width: 650px) {

            .navbar {
                flex-direction: column;
                padding: 20px;
            }

            .navbar a {
                display: inline-block;
                margin: 8px;
            }

            #home h1 {
                font-size: 32px;
            }

            .letter-card {
                padding: 20px;
            }

            .gallery,
            .reasons-container {
                grid-template-columns: 1fr;
            }

        }

    </style>

</head>

<body>

    <!-- NAVIGATION BAR -->

    <nav class="navbar">

        <h2>For Mama ♡</h2>

        <div>
            <a href="#home">Home</a>
            <a href="#letter">Love Letter</a>
            <a href="#reasons">Reasons</a>
            <a href="#memories">Memories</a>
        </div>

    </nav>


    <!-- HOMEPAGE -->

    <section id="home">

        <h1>Hello my beautiful Angel❤️</h1>

        <p>You are my favourite notification🥹.</p>

        <button onclick="showMessage()">
            Click for a surprise
        </button>

        <div id="surprise">

            <h2>My baby❤️</h2>

            <p>
                I just wanted to remind you how special you are to me.
                Uyangijabulisa Sisi, and I'm grateful to have you as my girlfriend.
            </p>

            <p>Love you dzown ❤️</p>

        </div>

    </section>


    <!-- LOVE LETTER -->

    <section id="letter" class="letter-section">

        <h2>A Letter For You❤️</h2>

        <div class="letter-card">

            <p>Sthandwa Sami❤️,</p>

            <p>
                I hope you always remember how special you are to me.
                I appreciate your presence, your smile, our conversations
                and all the little moments we share.
            </p>

            <p>
                You make ordinary moments feel beautiful, and I am
                grateful for the opportunity to create memories with you.
            </p>

            <p>
                Thank you for being you. ❤️
            </p>

        </div>

    </section>


    <!-- REASONS I LOVE YOU -->

    <section id="reasons" class="extra-section">

        <h2>Reasons I Love You</h2>

        <p>A little section dedicated to all the things that make you special.</p>

        <div class="reasons-container">

            <div class="reason-card">
                <h3>Your Smile ❤️</h3>
                <p>Your smile has a way of making my day better.</p>
            </div>

            <div class="reason-card">
                <h3>Your Personality🌷</h3>
                <p>I love the person you are and all the little things that make you you.</p>
            </div>

            <div class="reason-card">
                <h3>Our Conversations🤭</h3>
                <p>I appreciate every conversation and every moment we get to share.</p>
            </div>

            <div class="reason-card">
                <h3>Your Kindness🥹</h3>
                <p>The way you care and show up means so much to me.</p>
            </div>

            <div class="reason-card">
                <h3>Your Laugh❤️</h3>
                <p>One of those little things I never get tired of.</p>
            </div>

            <div class="reason-card">
                <h3>Simply You🌸</h3>
                <p>Because you don't have to be anyone else to be special to me.</p>
            </div>

        </div>

    </section>


    <!-- PHOTO GALLERY -->

    <section id="memories" class="memories-section">

        <h2>Our Memories 📸</h2>

        <p>Little moments, beautiful memories. ❤️</p>

        <div class="gallery">

            <div class="photo-card">
                <img src="images/first memory.jpeg" alt="Our first memory">
                <h3>Our first official date❤️</h3>
            </div>

            <div class="photo-card">
                <img src="images/first picture together.jpeg" alt="A favourite memory">
                <h3>Our first picture together🌷</h3>
            </div>

            <div class="photo-card">
                <img src="images/second memory.jpeg" alt="Another favourite memory">
                <h3>Our best memory🌷</h3>
            </div>

        </div>

    </section>


    <!-- FOOTER -->

    <footer>

        <p>Made with love, just for you❤️</p>

        <p>I LOVE YOU SO MUCH TYANI🌷</p>

    </footer>


    <!-- JAVASCRIPT -->

    <script>

        function showMessage() {

            document.getElementById("surprise").style.display = "block";

        }

    </script>

</body>

</html>
