<html>
<head>
    <title>Have a Good Day Everyone 💙</title>

    <style>
        body {
            margin: 0;
            font-family: Arial;
            text-align: center;
            overflow-x: hidden;
            animation: bgMove 8s infinite alternate;
        }

        /* background gradasi biru bergerak */
        @keyframes bgMove {
            0% { background: linear-gradient(45deg, #d0f0ff, #a0e0ff); }
            50% { background: linear-gradient(45deg, #b3ecff, #80d4ff); }
            100% { background: linear-gradient(45deg, #d0f0ff, #a0e0ff); }
        }

        h1 {
            color: #0077cc;
            font-size: 40px;
            animation: bounce 2s infinite;
        }

        @keyframes bounce {
            0%,100% {transform: translateY(0);}
            50% {transform: translateY(-10px);}
        }

        .box {
            background: #e6f7ff;
            margin: 20px;
            padding: 20px;
            border-radius: 20px;
            box-shadow: 0 0 15px #66ccff;
        }

        p {
            color: #005c99;
        }

        img {
            width: 200px;
            border-radius: 20px;
            margin: 10px;
            transition: 0.3s;
        }

        img:hover {
            transform: scale(1.1);
        }

        .btn {
            background: #3399ff;
            color: white;
            padding: 12px 25px;
            border-radius: 25px;
            text-decoration: none;
            display: inline-block;
            transition: 0.3s;
            cursor: pointer;
        }

        .btn:hover {
            background: #0077cc;
            transform: scale(1.1);
        }

        /* emoji jatuh */
        .drop {
            position: fixed;
            top: -10px;
            animation: fall linear infinite;
        }

        @keyframes fall {
            to {
                transform: translateY(100vh);
            }
        }

        /* efek klik */
        .pop {
            position: fixed;
            font-size: 25px;
            animation: popAnim 1s forwards;
        }

        @keyframes popAnim {
            0% {opacity: 1; transform: scale(1);}
            100% {opacity: 0; transform: scale(2) translateY(-50px);}
        }
    </style>
</head>

<body>

    <h1>💙 Have a Good Day Everyone 💙</h1>

    <div class="box">
        <p>helloow geyss ☁️💙</p>
        <p>semangat yah wee besok senin whehehe 🌊✨</p>
    </div>

    <div class="box">
        <h2>💙 Blue Gallery 💙</h2>

        <img src="https://i.pinimg.com/236x/0a/7f/6a/0a7f6a8d3f4e9a7d9b6c2f4a6c8e9b1a.jpg">
        <img src="https://i.pinimg.com/236x/5c/9a/3e/5c9a3e6f7a4d2b1c9e8f6a3b7d4c2e1f.jpg">
        <img src="https://i.pinimg.com/236x/2d/8c/4f/2d8c4f6a7b5c3e2d1a9f8c7b6e5d4a3b.jpg">
    </div>

    <div class="box">
        <h2>💌 massage from me 💌</h2>
        <p>have a good day all 💙✨</p>
        <p>this website mabe by quin!! 🌊💫</p>
    </div>

    <br>

    <div class="btn" onclick="funEffect()">Klik untuk Semangat 💙</div>

    <!-- musik -->
    <audio autoplay loop>
        <source src="https://www.bensound.com/bensound-music/bensound-creativeminds.mp3" type="audio/mpeg">
    </audio>

    <script>
        // emoji biru jatuh
        const emojis = ["💙","❄️","🌊","💧","🫧"];

        function createDrop() {
            const drop = document.createElement("div");
            drop.classList.add("drop");
            drop.innerHTML = emojis[Math.floor(Math.random()*emojis.length)];
            drop.style.left = Math.random() * 100 + "vw";
            drop.style.animationDuration = (Math.random() * 3 + 2) + "s";
            drop.style.fontSize = (Math.random() * 20 + 15) + "px";

            document.body.appendChild(drop);

            setTimeout(() => drop.remove(), 5000);
        }

        setInterval(createDrop, 300);

        // efek tombol
        function funEffect() {
            alert("Semangat yaa 💙 miss u so much geyss 🌊✨");

            for (let i = 0; i < 10; i++) {
                const pop = document.createElement("div");
                pop.classList.add("pop");
                pop.innerHTML = "💙";
                pop.style.left = Math.random() * 100 + "vw";
                pop.style.top = Math.random() * 100 + "vh";

                document.body.appendChild(pop);

                setTimeout(() => pop.remove(), 1000);
            }
        }
    </script>

</body>
</html>
