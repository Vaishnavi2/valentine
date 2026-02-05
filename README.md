<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Be My Valentine 💖</title>
    <style>
        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(to right, #ff758c, #ff7eb3);
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            margin: 0;
        }

        .card {
            background: white;
            padding: 40px;
            border-radius: 20px;
            text-align: center;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }

        h1 {
            color: #ff4b7d;
            margin-bottom: 30px;
        }

        button {
            padding: 12px 30px;
            font-size: 18px;
            border: none;
            border-radius: 30px;
            cursor: pointer;
            margin: 10px;
        }

        #yes {
            background-color: #ff4b7d;
            color: white;
        }

        #no {
            background-color: #ddd;
            position: absolute;
        }
    </style>
</head>
<body>

<div class="card">
    <h1>Will you be my Valentine? 💘</h1>
    <button id="yes" onclick="yesClicked()">Yes 💖</button>
    <button id="no">No 🙈</button>
</div>

<script>
    const noButton = document.getElementById("no");

    noButton.addEventListener("mouseover", moveButton);
    noButton.addEventListener("touchstart", moveButton);

    function moveButton() {
        const x = Math.random() * (window.innerWidth - noButton.offsetWidth);
        const y = Math.random() * (window.innerHeight - noButton.offsetHeight);
        noButton.style.left = x + "px";
        noButton.style.top = y + "px";
    }

    function yesClicked() {
        document.body.innerHTML = `
            <div style="text-align:center; color:white;">
                <h1>Yayyy! 💕😍</h1>
                <h2>You just made my Valentine special 💖</h2>
            </div>
        `;
    }
</script>

</body>
</html>
