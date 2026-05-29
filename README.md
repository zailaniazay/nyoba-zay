<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Animated Website</title>

<style>
  body {
    margin: 0;
    height: 100vh;
    overflow: hidden;
    background: linear-gradient(-45deg, #0f0c29, #302b63, #24243e, #000000);
    background-size: 400% 400%;
    animation: gradientMove 10s ease infinite;
    font-family: Arial, sans-serif;
    color: white;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
  }

  @keyframes gradientMove {
    0% {background-position: 0% 50%;}
    50% {background-position: 100% 50%;}
    100% {background-position: 0% 50%;}
  }

  .container {
    animation: fadeIn 2s ease-in-out;
  }

  @keyframes fadeIn {
    from {opacity: 0; transform: translateY(20px);}
    to {opacity: 1; transform: translateY(0);}
  }

  h1 {
    font-size: 3rem;
    text-shadow: 0 0 20px cyan;
    animation: glow 2s infinite alternate;
  }

  @keyframes glow {
    from {text-shadow: 0 0 10px cyan;}
    to {text-shadow: 0 0 30px #00ffff, 0 0 60px #00ffff;}
  }

  p {
    font-size: 1.2rem;
    opacity: 0.8;
  }

  .btn {
    margin-top: 20px;
    padding: 12px 25px;
    border: none;
    border-radius: 30px;
    background: cyan;
    color: black;
    font-weight: bold;
    cursor: pointer;
    transition: 0.3s;
  }

  .btn:hover {
    transform: scale(1.1);
    box-shadow: 0 0 20px cyan;
  }

  /* floating particles */
  .particle {
    position: absolute;
    width: 6px;
    height: 6px;
    background: white;
    border-radius: 50%;
    animation: float 6s infinite ease-in-out;
    opacity: 0.6;
  }

  @keyframes float {
    0% {transform: translateY(0);}
    50% {transform: translateY(-100px);}
    100% {transform: translateY(0);}
  }
</style>
</head>

<body>

<div class="container">
  <h1>Halo Zailaniazay ⚡</h1>
  <p>Website animasi kamu sudah hidup!</p>
  <button class="btn" onclick="alert('Welcome to your animated world!')">
    Klik Aku
  </button>
</div>

<script>
  // buat partikel random
  for (let i = 0; i < 30; i++) {
    let p = document.createElement("div");
    p.className = "particle";
    p.style.left = Math.random() * window.innerWidth + "px";
    p.style.top = Math.random() * window.innerHeight + "px";
    p.style.animationDuration = (3 + Math.random() * 5) + "s";
    document.body.appendChild(p);
  }
</script>

</body>
</html>
