# index.html
index.html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>عيد ميلاد منه 🎂💝</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Cairo', 'Arial', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
        }

        .login-container {
            background: rgba(255, 255, 255, 0.95);
            padding: 50px;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            text-align: center;
            max-width: 400px;
            backdrop-filter: blur(10px);
        }

        .login-container h1 {
            color: #764ba2;
            margin-bottom: 20px;
            font-size: 28px;
        }

        .login-container p {
            color: #666;
            margin-bottom: 30px;
            font-size: 16px;
        }

        .login-container input {
            width: 100%;
            padding: 15px;
            margin: 15px 0;
            border: 2px solid #ddd;
            border-radius: 10px;
            font-size: 16px;
            text-align: center;
            transition: all 0.3s;
        }

        .login-container input:focus {
            outline: none;
            border-color: #764ba2;
            box-shadow: 0 0 10px rgba(118, 75, 162, 0.3);
        }

        .login-btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 15px 40px;
            border: none;
            border-radius: 10px;
            font-size: 18px;
            cursor: pointer;
            transition: all 0.3s;
            width: 100%;
            margin-top: 20px;
        }

        .login-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 25px rgba(118, 75, 162, 0.4);
        }

        .error {
            color: #e74c3c;
            margin-top: 10px;
            font-size: 14px;
        }

        .main-container {
            display: none;
            width: 100%;
            height: 100vh;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            position: relative;
            overflow: hidden;
        }

        .main-container.show {
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        .particles {
            position: absolute;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
        }

        .particle {
            position: absolute;
            width: 10px;
            height: 10px;
            background: rgba(255, 255, 255, 0.5);
            border-radius: 50%;
            animation: float 6s infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px) translateX(0px); opacity: 0.5; }
            50% { transform: translateY(-100px) translateX(50px); opacity: 1; }
        }

        .content {
            text-align: center;
            color: white;
            z-index: 10;
            position: relative;
        }

        .content h1 {
            font-size: 60px;
            margin-bottom: 20px;
            text-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
            animation: slideIn 1s ease-out;
        }

        .content p {
            font-size: 24px;
            margin-bottom: 40px;
            animation: slideIn 1.2s ease-out;
        }

        .birthday-date {
            font-size: 20px;
            margin-bottom: 30px;
            opacity: 0.9;
            animation: slideIn 1.4s ease-out;
        }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .music-player {
            background: rgba(255, 255, 255, 0.2);
            padding: 30px;
            border-radius: 15px;
            margin: 40px 0;
            backdrop-filter: blur(10px);
            border: 2px solid rgba(255, 255, 255, 0.3);
        }

        .music-player audio {
            width: 100%;
            max-width: 400px;
            margin: 20px 0;
        }

        .message {
            background: rgba(255, 255, 255, 0.1);
            padding: 30px;
            border-radius: 15px;
            margin: 40px auto;
            max-width: 600px;
            font-size: 18px;
            line-height: 1.8;
            backdrop-filter: blur(10px);
            border: 2px solid rgba(255, 255, 255, 0.3);
            animation: fadeIn 2s ease-out;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .fireworks {
            position: fixed;
            width: 10px;
            height: 10px;
            background: #FFD700;
            border-radius: 50%;
            pointer-events: none;
        }

        .button-group {
            display: flex;
            gap: 20px;
            justify-content: center;
            margin-top: 40px;
            flex-wrap: wrap;
        }

        .btn {
            background: rgba(255, 255, 255, 0.2);
            color: white;
            border: 2px solid white;
            padding: 12px 30px;
            border-radius: 25px;
            font-size: 16px;
            cursor: pointer;
            transition: all 0.3s;
            backdrop-filter: blur(10px);
        }

        .btn:hover {
            background: rgba(255, 255, 255, 0.3);
            transform: scale(1.05);
        }

        .logout-btn {
            position: absolute;
            top: 20px;
            right: 20px;
            background: rgba(255, 255, 255, 0.2);
            color: white;
            border: 2px solid white;
            padding: 10px 20px;
            border-radius: 20px;
            cursor: pointer;
            transition: all 0.3s;
        }

        .logout-btn:hover {
            background: rgba(255, 255, 255, 0.3);
        }

        .heart {
            position: absolute;
            color: #FF69B4;
            font-size: 30px;
            animation: heartFloat 3s ease-out forwards;
            pointer-events: none;
        }

        @keyframes heartFloat {
            0% {
                transform: translateY(0) translateX(0) scale(1);
                opacity: 1;
            }
            100% {
                transform: translateY(-200px) translateX(100px) scale(0);
                opacity: 0;
            }
        }

        @media (max-width: 600px) {
            .content h1 {
                font-size: 40px;
            }
            .content p {
                font-size: 18px;
            }
            .login-container {
                margin: 20px;
            }
        }
    </style>
</head>
<body>
    <div class="login-container" id="loginContainer">
        <h1>🎂 عيد ميلاد سعيد 🎂</h1>
        <p>هذا الموقع خاص لك يا منه 💝</p>
        <input type="password" id="passwordInput" placeholder="أدخلي كلمة المرور" onkeypress="if(event.key==='Enter') login()">
        <button class="login-btn" onclick="login()">ادخل</button>
        <div class="error" id="errorMsg"></div>
    </div>

    <div class="main-container" id="mainContainer">
        <button class="logout-btn" onclick="logout()">خروج</button>
        <div class="particles" id="particles"></div>
        <div class="content">
            <h1>🎉 عيد ميلاد سعيد يا منه 🎉</h1>
            <p>كل عام وأنتِ أجمل وأسعد 💝</p>
            <p class="birthday-date">26 يونيو 2026</p>

            <div class="music-player">
                <h3 style="color: white; margin-bottom: 15px;">🎵 أغنيتك الخاصة 🎵</h3>
                <audio controls style="width: 100%;">
                    <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
                    متصفحك لا يدعم تشغيل الصوت
                </audio>
            </div>

            <div class="message">
                <p>
                    يا أجمل هدية من السماء 💫<br>
                    يا نور عيني ويا فرحتي 🌟<br>
                    <br>
                    في كل لحظة معك أحس بالسعادة والأمان<br>
                    حبك ملأ قلبي ونور طريقي 💕<br>
                    <br>
                    كل عام تكونين أقرب لقلبي<br>
                    وكل يوم معك يا منه أحلى من الحلم 🌹<br>
                    <br>
                    أتمنى لك عام مليء بالفرح والحب والسعادة 🎂💝
                </p>
            </div>

            <div class="button-group">
                <button class="btn" onclick="createFireworks()">🎆 احتفل معي!</button>
                <button class="btn" onclick="createHearts()">💕 إطلاق قلوب!</button>
            </div>
        </div>
    </div>

    <script>
        const PASSWORD = "1/10/2020";

        function login() {
            const input = document.getElementById('passwordInput');
            const errorMsg = document.getElementById('errorMsg');

            if (input.value === PASSWORD) {
                document.getElementById('loginContainer').style.display = 'none';
                document.getElementById('mainContainer').classList.add('show');
                createParticles();
                errorMsg.textContent = '';
            } else {
                errorMsg.textContent = '❌ كلمة المرور غير صحيحة';
                input.value = '';
            }
        }

        function logout() {
            document.getElementById('loginContainer').style.display = 'block';
            document.getElementById('mainContainer').classList.remove('show');
            document.getElementById('passwordInput').value = '';
        }

        function createParticles() {
            const particlesContainer = document.getElementById('particles');
            particlesContainer.innerHTML = '';
            for (let i = 0; i < 20; i++) {
                const particle = document.createElement('div');
                particle.className = 'particle';
                particle.style.left = Math.random() * 100 + '%';
                particle.style.top = Math.random() * 100 + '%';
                particle.style.animationDelay = Math.random() * 6 + 's';
                particlesContainer.appendChild(particle);
            }
        }

        function createFireworks() {
            for (let i = 0; i < 30; i++) {
                const firework = document.createElement('div');
                firework.className = 'fireworks';
                firework.style.left = window.innerWidth / 2 + 'px';
                firework.style.top = window.innerHeight / 2 + 'px';
                firework.style.background = ['#FFD700', '#FF69B4', '#87CEEB', '#FFB6C1', '#DDA0DD'][Math.floor(Math.random() * 5)];
                
                document.body.appendChild(firework);

                const angle = (Math.PI * 2 * i) / 30;
                const velocity = 5 + Math.random() * 5;
                let x = window.innerWidth / 2;
                let y = window.innerHeight / 2;
                let vx = Math.cos(angle) * velocity;
                let vy = Math.sin(angle) * velocity;

                let life = 1;
                const interval = setInterval(() => {
                    life -= 0.02;
                    x += vx;
                    y += vy;
                    vy += 0.1;

                    firework.style.left = x + 'px';
                    firework.style.top = y + 'px';
                    firework.style.opacity = life;

                    if (life <= 0) {
                        clearInterval(interval);
                        firework.remove();
                    }
                }, 20);
            }
        }

        function createHearts() {
            for (let i = 0; i < 15; i++) {
                const heart = document.createElement('div');
                heart.className = 'heart';
                heart.textContent = '❤️';
                heart.style.left = Math.random() * window.innerWidth + 'px';
                heart.style.top = window.innerHeight + 'px';
                heart.style.animationDuration = (2 + Math.random() * 2) + 's';
                document.body.appendChild(heart);

                setTimeout(() => heart.remove(), 4000);
            }
        }

        document.addEventListener('mousemove', (e) => {
            if (Math.random() < 0.02) {
                const heart = document.createElement('div');
                heart.className = 'heart';
                heart.textContent = '✨';
                heart.style.left = e.clientX + 'px';
                heart.style.top = e.clientY + 'px';
                heart.style.animationDuration = '2s';
                document.body.appendChild(heart);

                setTimeout(() => heart.remove(), 2000);
            }
        });
    </script>
</body>
</html>
