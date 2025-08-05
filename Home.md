Welcome to the bestfriend-site wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Official Best Friend 💖</title>
  <style>
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      overflow: hidden;
    }

    .card {
      background: white;
      padding: 40px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 10px 30px rgba(0,0,0,0.2);
      animation: float 3s ease-in-out infinite;
      position: relative;
      max-width: 500px;
    }

    .card h1 {
      font-size: 2.5rem;
      color: #ff4b5c;
      margin-bottom: 20px;
    }

    .card p {
      font-size: 1.2rem;
      color: #333;
      margin: 10px 0;
    }

    .heart {
      position: absolute;
      top: -20px;
      left: 50%;
      transform: translateX(-50%);
      font-size: 40px;
      color: #ff4b5c;
      animation: heartbeat 1.5s infinite;
    }

    @keyframes float {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-15px); }
    }

    @keyframes heartbeat {
      0% { transform: scale(1) translateX(-50%); }
      25% { transform: scale(1.3) translateX(-50%); }
      50% { transform: scale(1) translateX(-50%); }
      75% { transform: scale(1.3) translateX(-50%); }
      100% { transform: scale(1) translateX(-50%); }
    }

    /* Falling stars animation */
    .star {
      position: absolute;
      width: 5px;
      height: 5px;
      background: white;
      border-radius: 50%;
      animation: fall 5s linear infinite;
    }

    @keyframes fall {
      from { transform: translateY(-10px); opacity: 1; }
      to { transform: translateY(100vh); opacity: 0; }
    }
  </style>
</head>
<body>

  <div class="card">
    <div class="heart">❤️</div>
    <h1>Red Forest Will you be my Official Best Friend 💕</h1>
    <p>Besties forever, no matter what! 🌸</p>
    <p>You make life more fun, brighter, and happier ✨</p>
    <p>Thank you for being YOU 💖</p>
  </div>

  <script>
    // Create falling stars effect
    function createStar() {
      const star = document.createElement('div');
      star.classList.add('star');
      star.style.left = Math.random() * window.innerWidth + 'px';
      star.style.animationDuration = (2 + Math.random() * 3) + 's';
      document.body.appendChild(star);

      setTimeout(() => {
        star.remove();
      }, 5000);
    }

    setInterval(createStar, 300);
  </script>

</body>
</html>
