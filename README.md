# Priti.-and-Sagar.-
Wedding of Priti and Sagar 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Priti & Sagar Wedding</title>
    <link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Montserrat:wght@300;400&display=swap" rel="stylesheet">
    <style>
        :root {
            --peacock-blue: #005f73;
            --gold: #c4a006;
            --cream: #fdfcf0;
            --wax-red: #9e1b32;
        }

        body, html { margin: 0; padding: 0; overflow-x: hidden; font-family: 'Montserrat', sans-serif; background: var(--cream); }

        /* WAX SEAL OVERLAY */
        #envelope-overlay {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: var(--cream);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 1000;
            transition: opacity 1.5s ease, visibility 1.5s;
        }

        .wax-seal {
            width: 120px;
            height: 120px;
            background: var(--wax-red);
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3), inset 0 0 15px rgba(0,0,0,0.5);
            border: 2px solid #7a1526;
            transition: transform 0.3s ease;
            position: relative;
        }

        .wax-seal:hover { transform: scale(1.1); }

        /* Peacock Logo on Seal */
        .wax-seal img { width: 60px; filter: brightness(0) invert(1); opacity: 0.8; }

        .wax-seal::after {
            content: "Click to Open";
            position: absolute;
            bottom: -40px;
            font-family: 'Great Vibes', cursive;
            font-size: 1.5rem;
            color: var(--wax-red);
            width: 150px;
        }

        /* HIDDEN CONTENT UNTIL CLICK */
        #main-content { opacity: 0; transition: opacity 2s ease; padding-top: 50px; }

        /* AESTHETIC STYLING */
        .hero-section {
            height: 80vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            color: var(--peacock-blue);
        }

        h1 { font-family: 'Great Vibes', cursive; font-size: 4.5rem; margin: 10px 0; color: var(--gold); }
        .date-text { letter-spacing: 4px; text-transform: uppercase; font-weight: 300; }

        /* COUNTDOWN */
        #countdown { display: flex; gap: 15px; margin-top: 30px; }
        .time-unit { background: var(--peacock-blue); color: white; padding: 10px; border-radius: 8px; min-width: 60px; }

        .venue-card {
            background: white;
            border: 1px solid var(--gold);
            margin: 20px auto;
            max-width: 600px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            border-radius: 20px;
        }

        .btn {
            background: var(--peacock-blue);
            color: white;
            padding: 12px 30px;
            border-radius: 30px;
            text-decoration: none;
            display: inline-block;
            margin-top: 15px;
            transition: 0.3s;
        }
        
        .btn:hover { background: var(--gold); }
    </style>
</head>
<body>

    <div id="envelope-overlay" onclick="openCard()">
        <div class="wax-seal">
            <img src="https://cdn-icons-png.flaticon.com/512/2613/2613803.png" alt="Peacock">
        </div>
    </div>

    <audio id="weddingMusic" loop>
        <source src="YOUR_SONG_URL_HERE" type="audio/mpeg">
    </audio>

    <div id="main-content">
        <section class="hero-section">
            <p class="date-text">Save the Date</p>
            <h1>Priti & Sagar</h1>
            <p>03 . 05 . 2026</p>
            <div id="countdown"></div>
        </section>

        <section class="venue-card">
            <h2 style="color:var(--peacock-blue); font-family: 'Great Vibes', cursive; font-size: 2.5rem;">Haldi Ceremony</h2>
            <p>May 2, 2026 | 7:00 PM</p>
            <hr style="width: 50%; border: 0.5px solid var(--gold);">
            <h2 style="color:var(--peacock-blue); font-family: 'Great Vibes', cursive; font-size: 2.5rem;">The Wedding</h2>
            <p>May 3, 2026 | 12:35 PM</p>
            <p><strong>Location:</strong> Tondapur, Taluka Jamner, Dist. Jalgaon</p>
            <a href="https://www.google.com/maps/search/Tondapur+Jamner" class="btn" target="_blank">Open in Google Maps</a>
        </section>

        <section style="padding: 50px;">
            <h3 style="color: var(--gold);">RSVP & Gallery</h3>
            <p>"We can't wait to celebrate with you!"</p>
            <div style="display: flex; justify-content: center; gap: 20px;">
                <a href="#" class="btn">RSVP Here</a>
                <a href="#" class="btn">Upload Photos</a>
            </div>
        </section>
    </div>

    <script>
        function openCard() {
            // Hide Overlay
            document.getElementById('envelope-overlay').style.opacity = '0';
            setTimeout(() => {
                document.getElementById('envelope-overlay').style.visibility = 'hidden';
                document.getElementById('main-content').style.opacity = '1';
            }, 1000);

            // Play Music
            const music = document.getElementById('weddingMusic');
            music.play();
        }

        // Countdown Logic
        const weddingDate = new Date("May 3, 2026 12:35:00").getTime();
        setInterval(function() {
            const now = new Date().getTime();
            const diff = weddingDate - now;
            const d = Math.floor(diff / (1000 * 60 * 60 * 24));
            const h = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const m = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
            const s = Math.floor((diff % (1000 * 60)) / 1000);
            document.getElementById("countdown").innerHTML = `
                <div class="time-unit">${d}d</div>
                <div class="time-unit">${h}h</div>
                <div class="time-unit">${m}m</div>
                <div class="time-unit">${s}s</div>
            `;
        }, 1000);
    </script>
</body>
</html>
