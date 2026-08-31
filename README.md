```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Kauren ❤️</title>

<style>
    * {
        box-sizing: border-box;
        margin: 0;
        padding: 0;
        font-family: Arial, sans-serif;
    }

    body {
        min-height: 100vh;
        display: flex;
        justify-content: center;
        align-items: center;
        background: linear-gradient(135deg, #14001f, #3b075c, #10001a);
        color: white;
        overflow: hidden;
    }

    .stars {
        position: fixed;
        inset: 0;
        pointer-events: none;
    }

    .star {
        position: absolute;
        width: 3px;
        height: 3px;
        background: white;
        border-radius: 50%;
        animation: twinkle 2s infinite alternate;
    }

    @keyframes twinkle {
        from { opacity: .2; }
        to { opacity: 1; }
    }

    .box {
        width: 90%;
        max-width: 600px;
        text-align: center;
        padding: 40px 25px;
        background: rgba(255,255,255,.08);
        border: 1px solid rgba(255,255,255,.2);
        border-radius: 25px;
        backdrop-filter: blur(12px);
        box-shadow: 0 0 40px rgba(200,100,255,.25);
        z-index: 2;
    }

    .step {
        display: none;
        animation: appear .7s ease;
    }

    .step.active {
        display: block;
    }

    @keyframes appear {
        from {
            opacity: 0;
            transform: translateY(20px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    h1 {
        font-size: 42px;
        margin-bottom: 20px;
    }

    h2 {
        font-size: 30px;
        margin-bottom: 20px;
    }

    p {
        font-size: 18px;
        line-height: 1.7;
        margin-bottom: 25px;
        color: #eee;
    }

    .date {
        font-size: 70px;
        font-weight: bold;
        color: #ffd6ff;
        text-shadow: 0 0 25px #ff7cff;
        margin: 20px;
    }

    button {
        border: none;
        padding: 13px 28px;
        border-radius: 30px;
        background: linear-gradient(90deg, #ff4ecd, #9b5cff);
        color: white;
        font-size: 17px;
        cursor: pointer;
        transition: .3s;
        box-shadow: 0 5px 20px rgba(255,70,220,.3);
    }

    button:hover {
        transform: scale(1.08);
        box-shadow: 0 0 25px #ff4ecd;
    }

    .heart {
        font-size: 70px;
        animation: heartbeat 1s infinite;
    }

    @keyframes heartbeat {
        50% { transform: scale(1.2); }
    }

    .name {
        color: #ff9dea;
        text-shadow: 0 0 15px #ff4ecd;
    }

    .signature {
        margin-top: 30px;
        font-style: italic;
        color: #dcbcff;
    }

    #finalMessage {
        font-size: 22px;
        color: #ffe0fa;
        line-height: 1.8;
    }

    .confetti {
        position: fixed;
        top: -20px;
        width: 10px;
        height: 10px;
        animation: fall 4s linear forwards;
        z-index: 5;
    }

    @keyframes fall {
        to {
            transform: translateY(110vh) rotate(720deg);
            opacity: 0;
        }
    }
</style>
</head>

<body>

<div class="stars" id="stars"></div>

<div class="box">

    <!-- STEP 1 -->
    <div class="step active" id="step1">
        <div class="heart">💜</div>
        <h1>Hey...</h1>
        <p>
            I made something special for someone<br>
            whose birthday is coming very soon.
        </p>
        <button onclick="nextStep(2)">Open the surprise ✨</button>
    </div>

    <!-- STEP 2 -->
    <div class="step" id="step2">
        <h2>Do you know this date?</h2>
        <div class="date">11<br><small>SEPTEMBER</small></div>
        <p>
            A very important day because<br>
            someone amazing was born on this day. 👀
        </p>
        <button onclick="nextStep(3)">I think I know... 🤔</button>
    </div>

    <!-- STEP 3 -->
    <div class="step" id="step3">
        <div class="heart">🎂</div>
        <h1>It's <span class="name">KAUREN</span>! 🎉</h1>

        <p>
            Happy Birthday to the person who deserves
            a day filled with happiness, laughter,
            amazing memories and lots of cake! 🎂✨
        </p>

        <button onclick="nextStep(4); celebrate()">One last thing... 💫</button>
    </div>

    <!-- STEP 4 -->
    <div class="step" id="step4">
        <div class="heart">💖</div>

        <h2>Dear <span class="name">Kauren</span>,</h2>

        <p id="finalMessage">
            I may not be the best coder in the world...
            but I coded this little surprise especially
            for you. ❤️
            <br><br>
            May your new year be filled with
            happiness, success, laughter and
            unforgettable moments.
            <br><br>
            Keep smiling and keep being you! ✨
        </p>

        <div class="signature">
            — With love from your brother,<br>
            <strong>Aanish ❤️</strong>
        </div>
    </div>

</div>

<script>

    // Create stars
    const stars = document.getElementById("stars");

    for (let i = 0; i < 100; i++) {
        const star = document.createElement("div");
        star.className = "star";

        star.style.left = Math.random() * 100 + "%";
        star.style.top = Math.random() * 100 + "%";
        star.style.animationDelay = Math.random() * 2 + "s";

        stars.appendChild(star);
    }

    // Change steps
    function nextStep(number) {

        document.querySelectorAll(".step").forEach(step => {
            step.classList.remove("active");
        });

        document.getElementById("step" + number).classList.add("active");
    }

    // Birthday celebration
    function celebrate() {

        for (let i = 0; i < 100; i++) {

            const confetti = document.createElement("div");
            confetti.className = "confetti";

            confetti.innerHTML = ["💜", "💖", "✨", "🎉", "🎊"][Math.floor(Math.random() * 5)];

            confetti.style.left = Math.random() * 100 + "vw";
            confetti.style.fontSize = (10 + Math.random() * 20) + "px";
            confetti.style.animationDuration = (2 + Math.random() * 3) + "s";

            document.body.appendChild(confetti);

            setTimeout(() => {
                confetti.remove();
            }, 5000);
        }
    }

</script>

</body>
</html>
```

