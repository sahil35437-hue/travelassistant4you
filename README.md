<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TravelAssistant</title>

    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #f5f5f5;
        }

        header {
            background: #0077cc;
            color: white;
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        header nav a {
            color: white;
            margin-left: 15px;
            text-decoration: none;
            font-weight: bold;
        }

        .hero {
            text-align: center;
            padding: 80px 20px;
            background: url('https://images.unsplash.com/photo-1507525428034-b723cf961d3e') center/cover;
            color: white;
        }

        .hero button {
            padding: 12px 25px;
            background: #0077cc;
            color: white;
            border: none;
            cursor: pointer;
            font-size: 16px;
        }

        .section {
            padding: 40px 20px;
            text-align: center;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }

        .card {
            background: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            font-size: 18px;
        }

        footer {
            background: #0077cc;
            color: white;
            text-align: center;
            padding: 20px;
        }
    </style>

</head>
<body>

    <header>
        <h1>TravelAssistant</h1>
        <nav>
            <a href="#features">Features</a>
            <a href="#destinations">Destinations</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <section class="hero">
        <h2>Your Smart Companion for Every Journey</h2>
        <p>Plan, explore, and travel with confidence.</p>
        <button onclick="alert('Feature coming soon!')">Get Started</button>
    </section>

    <section id="features" class="section">
        <h2>Features</h2>
        <div class="grid">
            <div class="card">🌎 Smart Destination Suggestions</div>
            <div class="card">🧳 Personalized Travel Plans</div>
            <div class="card">💬 Real‑time Assistance</div>
            <div class="card">📍 Interactive Maps</div>
        </div>
    </section>

    <section id="destinations" class="section">
        <h2>Popular Destinations</h2>
        <ul>
            <li>Paris, France</li>
            <li>Tokyo, Japan</li>
            <li>Toronto, Canada</li>
            <li>Dubai, UAE</li>
        </ul>
    </section>

    <footer id="contact">
        <p>Contact us: travelassistant@example.com</p>
        <p>© 2026 TravelAssistant</p>
    </footer>

    <script>
        console.log("TravelAssistant website loaded!");
    </script>

</body>
</html>
