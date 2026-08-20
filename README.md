# Untuk-kamu
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Pertanyaan Untukmu 💗</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 0;
    height: 100vh;
    overflow: hidden;
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #ffd6e7, #ffeef5);
    display: flex;
    justify-content: center;
    align-items: center;
}

.container {
    width: 90%;
    max-width: 400px;
    text-align: center;
    background: white;
    padding: 30px 20px;
    border-radius: 25px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.15);
}

.emoji {
    font-size: 80px;
    animation: goyang 1.5s infinite;
}

h1 {
    color: #ff4f87;
    font-size: 25px;
    margin: 15px 0;
}

p {
    color: #777;
    font-size: 16px;
}

.tombol {
    margin-top: 25px;
    display: flex;
    justify-content: center;
    gap: 15px;
}

button {
    border: none;
    padding: 12px 25px;
    border-radius: 30px;
    font-size: 17px;
    font-weight: bold;
    cursor: pointer;
}

#yes {
    background: #ff4f87;
    color: white;
}

#no {
    background: #ddd;
    color: #555;
    position: relative;
}

#hasil {
    display: none;
}

#hasil h1 {
    font-size: 30px;
}

.hati {
    position: absolute;
    font-size: 25px;
    animation: naik 4s linear forwards;
    bottom: -50px;
}

@keyframes goyang {
    0%, 100% {
        transform: rotate(-5deg);
    }

    50% {
        transform: rotate(5deg);
    }
}

@keyframes naik {
    0% {
        transform: translateY(0) rotate(0);
        opacity: 1;
    }

    100% {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
    }
}
</style>
</head>

<body>

<div class="container" id="pertanyaan">

    <div class="emoji">🥺</div>

    <h1>
        Apakah kamu mau<br>
        jadi pacar aku?
    </h1>

    <p>
        Jawab dengan jujur yaa 😳
    </p>

    <div class="tombol">
        <button id="yes" onclick="jawabYes()">
            YES 💗
        </button>

        <button id="no" onclick="kabur()">
            NO 😭
        </button>
    </div>

</div>


<div class="container" id="hasil">

    <div class="emoji">🥰</div>

    <h1>
        YEAYYY! 💗
    </h1>

    <p>
        Aku tahu kamu bakal pilih YES 😭❤️
    </p>

    <h2>
        💕✨💗✨💕
    </h2>

</div>


<script>

function jawabYes() {

    document.getElementById("pertanyaan").style.display = "none";

    document.getElementById("hasil").style.display = "block";

    // Membuat banyak hati
    for (let i = 0; i < 30; i++) {
        buatHati();
    }
}


function buatHati() {

    const hati = document.createElement("div");

    hati.className = "hati";

    hati.innerHTML = "❤️";

    hati.style.left = Math.random() * 100 + "vw";

    hati.style.animationDuration =
        (2 + Math.random() * 3) + "s";

    document.body.appendChild(hati);

    setTimeout(() => {
        hati.remove();
    }, 5000);
}


function kabur() {

    const tombolNo = document.getElementById("no");

    const maxX = window.innerWidth - tombolNo.offsetWidth - 20;

    const maxY = window.innerHeight - tombolNo.offsetHeight - 20;

    const x = Math.random() * maxX;

    const y = Math.random() * maxY;

    tombolNo.style.position = "fixed";

    tombolNo.style.left = x + "px";

    tombolNo.style.top = y + "px";
}

</script>

</body>
</html>
