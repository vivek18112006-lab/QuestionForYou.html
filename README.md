# QuestionForYou.html
Valentine for girlfriend 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Will You Be My Valentine?</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            background-color: #f0f8ff;
            color: #333;
            padding: 50px;
        }
        h1 {
            color: #ff69b4;
        }
        .buttons {
            margin-top: 50px;
        }
        button {
            padding: 15px 30px;
            font-size: 18px;
            margin: 20px;
            cursor: pointer;
            border: none;
            border-radius: 5px;
        }
        #yesBtn {
            background-color: #32cd32;
            color: white;
        }
        #noBtn {
            background-color: #ff4500;
            color: white;
            position: relative;
        }
        #note {
            margin-top: 30px;
            font-size: 16px;
            color: #ff69b4;
            display: none;
        }
    </style>
</head>
<body>
    <h1>Leshika, will you be my valentine?</h1>
    <div class="buttons">
        <button id="yesBtn">Yes</button>
        <button id="noBtn">No</button>
    </div>
    <div id="note"></div>

    <script>
        const noBtn = document.getElementById('noBtn');
        const yesBtn = document.getElementById('yesBtn');
        const note = document.getElementById('note');

        const notes = [
            "Think again! 😘",
            "Are you sure? 💕",
            "Don't break my heart! ❤️",
            "Give it another thought! 🌹",
            "Please say yes! 🥰",
            "You're my favorite! 😍",
            "Let's make it official! 💑",
            "No isn't an option! 😉"
        ];

        noBtn.addEventListener('mouseover', moveButton);
        noBtn.addEventListener('click', moveButton); // In case they manage to click it

        function moveButton() {
            // Move to random position
            const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);
            const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);
            noBtn.style.position = 'absolute';
            noBtn.style.left = `${x}px`;
            noBtn.style.top = `${y}px`;

            // Show a random note
            const randomNote = notes[Math.floor(Math.random() * notes.length)];
            note.textContent = randomNote;
            note.style.display = 'block';
        }

        yesBtn.addEventListener('click', () => {
            alert('Yay! I knew you would say yes! Happy Valentine\'s Day, Leshika! ❤️');
            // You can customize this response, maybe show a full page message or redirect.
        });
    </script>
</body>
</html>
