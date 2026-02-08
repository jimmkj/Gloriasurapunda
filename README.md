<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Eternal Love for Gloria</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Playfair+Display:wght@700&family=Great+Vibes&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            background: #0a0a1a;
            min-height: 100vh;
            overflow-x: hidden;
            color: #ffebf3;
            font-family: 'Playfair Display', serif;
            position: relative;
        }
        
        /* Animated starry background */
        .stars {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 1;
        }
        
        .star {
            position: absolute;
            background-color: white;
            border-radius: 50%;
            animation: twinkle linear infinite;
        }
        
        @keyframes twinkle {
            0%, 100% { opacity: 0.2; }
            50% { opacity: 1; }
        }
        
        /* Main container with glowing border */
        .container {
            max-width: 1000px;
            width: 90%;
            margin: 40px auto;
            background: rgba(20, 5, 30, 0.85);
            border-radius: 30px;
            padding: 50px;
            position: relative;
            z-index: 10;
            box-shadow: 
                0 0 60px rgba(255, 105, 180, 0.4),
                0 0 100px rgba(147, 112, 219, 0.3),
                inset 0 0 30px rgba(255, 20, 147, 0.2);
            border: 3px solid transparent;
            background-clip: padding-box;
            animation: borderGlow 8s infinite alternate;
        }
        
        @keyframes borderGlow {
            0% {
                box-shadow: 
                    0 0 60px rgba(255, 105, 180, 0.4),
                    0 0 100px rgba(147, 112, 219, 0.3),
                    inset 0 0 30px rgba(255, 20, 147, 0.2);
                border-color: rgba(255, 105, 180, 0.5);
            }
            100% {
                box-shadow: 
                    0 0 80px rgba(255, 20, 147, 0.6),
                    0 0 120px rgba(186, 85, 211, 0.4),
                    inset 0 0 40px rgba(147, 112, 219, 0.3);
                border-color: rgba(255, 182, 193, 0.7);
            }
        }
        
        .header {
            text-align: center;
            margin-bottom: 50px;
            position: relative;
        }
        
        h1 {
            font-family: 'Great Vibes', cursive;
            font-size: 5.5rem;
            background: linear-gradient(to right, #ffb6c1, #ff69b4, #db7093);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            margin-bottom: 15px;
            text-shadow: 0 0 20px rgba(255, 105, 180, 0.5);
            letter-spacing: 2px;
            animation: titleGlow 3s ease-in-out infinite alternate;
        }
        
        @keyframes titleGlow {
            0% { text-shadow: 0 0 20px rgba(255, 105, 180, 0.5); }
            100% { text-shadow: 0 0 30px rgba(255, 182, 193, 0.8), 0 0 40px rgba(219, 112, 147, 0.6); }
        }
        
        .anniversary {
            font-family: 'Dancing Script', cursive;
            font-size: 2.8rem;
            color: #ffccd5;
            margin-bottom: 30px;
            position: relative;
            display: inline-block;
            padding: 0 20px;
        }
        
        .anniversary:before, .anniversary:after {
            content: "✦";
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            color: #ff69b4;
            font-size: 1.8rem;
            animation: spin 10s linear infinite;
        }
        
        .anniversary:before {
            left: -15px;
        }
        
        .anniversary:after {
            right: -15px;
        }
        
        @keyframes spin {
            100% { transform: translateY(-50%) rotate(360deg); }
        }
        
        .love-timeline {
            display: flex;
            justify-content: center;
            align-items: center;
            margin: 40px 0;
            gap: 30px;
            flex-wrap: wrap;
        }
        
        .timeline-item {
            text-align: center;
            padding: 20px;
            background: rgba(255, 182, 193, 0.1);
            border-radius: 20px;
            min-width: 200px;
            backdrop-filter: blur(5px);
            border: 1px solid rgba(255, 105, 180, 0.3);
            transition: transform 0.3s;
        }
        
        .timeline-item:hover {
            transform: translateY(-10px);
        }
        
        .timeline-item .number {
            font-size: 3.5rem;
            color: #ffb6c1;
            font-weight: bold;
            display: block;
            margin-bottom: 10px;
        }
        
        .timeline-item .label {
            font-size: 1.3rem;
            color: #ffccd5;
        }
        
        /* Heart pulse animation in the center */
        .heart-center {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 8rem;
            color: #ff1493;
            z-index: 5;
            opacity: 0.15;
            animation: heartbeat 1.5s ease-in-out infinite;
            pointer-events: none;
        }
        
        @keyframes heartbeat {
            0%, 100% { transform: translate(-50%, -50%) scale(1); }
            50% { transform: translate(-50%, -50%) scale(1.2); }
        }
        
        /* Flying emojis - CONSTANT MOTION */
        .floating-emojis {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 2;
        }
        
        .emoji {
            position: absolute;
            font-size: 2.5rem;
            opacity: 0;
            animation: floatAround 20s linear infinite;
            filter: drop-shadow(0 0 8px rgba(255, 255, 255, 0.7));
        }
        
        @keyframes floatAround {
            0% {
                transform: translate(0, 0) rotate(0deg);
                opacity: 0;
            }
            10% {
                opacity: 1;
            }
            90% {
                opacity: 1;
            }
            100% {
                transform: translate(calc(100vw * var(--tx)), calc(100vh * var(--ty))) rotate(720deg);
                opacity: 0;
            }
        }
        
        /* Floating message "Gloria be my valentine" */
        .floating-message-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 3;
        }
        
        .floating-message {
            position: absolute;
            font-family: 'Dancing Script', cursive;
            font-size: 2.8rem;
            color: #ffb6c1;
            text-shadow: 0 0 15px rgba(255, 20, 147, 0.9);
            white-space: nowrap;
            opacity: 0;
            animation: messageFloat 25s linear infinite;
            font-weight: bold;
        }
        
        @keyframes messageFloat {
            0% {
                transform: translate(0, 0) rotate(0deg);
                opacity: 0;
            }
            5% {
                opacity: 1;
            }
            95% {
                opacity: 1;
            }
            100% {
                transform: translate(calc(100vw * var(--mx)), calc(100vh * var(--my))) rotate(360deg);
                opacity: 0;
            }
        }
        
        /* Love letter section */
        .love-letter {
            background: rgba(30, 10, 40, 0.7);
            border-radius: 25px;
            padding: 50px;
            margin: 40px 0;
            position: relative;
            border-left: 8px solid #ff69b4;
            box-shadow: inset 0 0 30px rgba(0, 0, 0, 0.5);
            backdrop-filter: blur(10px);
        }
        
        .love-letter:before {
            content: "";
            position: absolute;
            top: -20px;
            left: 50%;
            transform: translateX(-50%);
            width: 100px;
            height: 40px;
            background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 40'%3E%3Cpath d='M50,0 C70,0 90,20 100,40 L0,40 C10,20 30,0 50,0 Z' fill='%23ff69b4'/%3E%3C/svg%3E");
            background-size: contain;
            background-repeat: no-repeat;
        }
        
        .letter-content {
            font-size: 1.5rem;
            line-height: 1.9;
            color: #f8d7e6;
            text-align: justify;
            position: relative;
            z-index: 2;
        }
        
        .letter-content p {
            margin-bottom: 25px;
        }
        
        .signature {
            text-align: right;
            margin-top: 40px;
            font-family: 'Dancing Script', cursive;
            font-size: 3rem;
            color: #ffb6c1;
            position: relative;
        }
        
        .signature:before {
            content: "";
            position: absolute;
            right: 0;
            bottom: -15px;
            width: 200px;
            height: 2px;
            background: linear-gradient(to left, #ff69b4, transparent);
        }
        
        /* Valentine question with grand animation */
        .valentine-question {
            text-align: center;
            margin: 60px 0;
            position: relative;
            padding: 40px;
            background: rgba(255, 20, 147, 0.1);
            border-radius: 30px;
            overflow: hidden;
        }
        
        .valentine-question:before {
            content: "";
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 5px;
            background: linear-gradient(to right, transparent, #ff69b4, #ff1493, #ff69b4, transparent);
            animation: slideLine 3s linear infinite;
        }
        
        @keyframes slideLine {
            0% { background-position: -200px 0; }
            100% { background-position: 200px 0; }
        }
        
        .question-text {
            font-family: 'Great Vibes', cursive;
            font-size: 4.5rem;
            background: linear-gradient(to right, #ffb6c1, #ff69b4, #ff1493, #ff69b4, #ffb6c1);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            animation: textShine 3s ease-in-out infinite alternate;
            text-shadow: 0 0 20px rgba(255, 20, 147, 0.5);
            margin-bottom: 20px;
        }
        
        @keyframes textShine {
            0% { background-position: 0% 50%; }
            100% { background-position: 100% 50%; }
        }
        
        .question-subtext {
            font-size: 1.8rem;
            color: #ffccd5;
            font-style: italic;
        }
        
        /* Interactive buttons */
        .button-container {
            display: flex;
            justify-content: center;
            gap: 40px;
            margin: 60px 0 40px;
            flex-wrap: wrap;
        }
        
        .btn {
            padding: 22px 60px;
            font-size: 1.8rem;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-weight: bold;
            transition: all 0.4s;
            position: relative;
            overflow: hidden;
            z-index: 2;
            font-family: 'Playfair Display', serif;
            letter-spacing: 1px;
        }
        
        .btn:before {
            content: "";
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
            transition: 0.5s;
            z-index: -1;
        }
        
        .btn:hover:before {
            left: 100%;
        }
        
        .yes-btn {
            background: linear-gradient(135deg, #ff1493, #ff69b4);
            color: white;
            box-shadow: 0 10px 30px rgba(255, 20, 147, 0.5);
        }
        
        .yes-btn:hover {
            transform: translateY(-10px) scale(1.05);
            box-shadow: 0 20px 40px rgba(255, 20, 147, 0.7);
        }
        
        .no-btn {
            background: linear-gradient(135deg, #6a5acd, #9370db);
            color: white;
            box-shadow: 0 10px 30px rgba(147, 112, 219, 0.5);
        }
        
        .no-btn:hover {
            transform: translateY(-10px) scale(1.05);
            box-shadow: 0 20px 40px rgba(147, 112, 219, 0.7);
        }
        
        /* Photo memories section */
        .memories {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
            gap: 25px;
            margin: 60px 0;
        }
        
        .memory-frame {
            height: 220px;
            border-radius: 20px;
            background: rgba(255, 182, 193, 0.1);
            display: flex;
            align-items: center;
            justify-content: center;
            border: 2px solid rgba(255, 105, 180, 0.4);
            font-size: 4rem;
            color: #ffb6c1;
            transition: all 0.4s;
            position: relative;
            overflow: hidden;
        }
        
        .memory-frame:hover {
            transform: scale(1.08) rotate(5deg);
            box-shadow: 0 15px 30px rgba(255, 105, 180, 0.4);
            border-color: #ff69b4;
        }
        
        .memory-frame:after {
            content: "";
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(45deg, transparent, rgba(255, 20, 147, 0.1), transparent);
            z-index: 1;
        }
        
        /* Footer with romantic message */
        .footer {
            text-align: center;
            margin-top: 60px;
            padding-top: 40px;
            border-top: 1px solid rgba(255, 105, 180, 0.3);
            color: #d8bfd8;
            font-size: 1.4rem;
            position: relative;
        }
        
        .footer:before {
            content: "♡";
            position: absolute;
            top: -15px;
            left: 50%;
            transform: translateX(-50%);
            background: #0a0a1a;
            padding: 0 20px;
            color: #ff69b4;
            font-size: 2rem;
        }
        
        /* Responsive design */
        @media (max-width: 1100px) {
            .container { padding: 40px; width: 95%; }
            h1 { font-size: 4.5rem; }
            .question-text { font-size: 3.8rem; }
            .letter-content { font-size: 1.3rem; }
        }
        
        @media (max-width: 768px) {
            .container { padding: 30px; }
            h1 { font-size: 3.5rem; }
            .anniversary { font-size: 2.2rem; }
            .question-text { font-size: 3rem; }
            .btn { padding: 18px 40px; font-size: 1.5rem; }
            .timeline-item { min-width: 150px; }
            .floating-message { font-size: 2.2rem; }
            .signature { font-size: 2.5rem; }
        }
        
        @media (max-width: 480px) {
            h1 { font-size: 2.8rem; }
            .anniversary { font-size: 1.8rem; }
            .question-text { font-size: 2.5rem; }
            .button-container { flex-direction: column; align-items: center; }
            .btn { width: 100%; max-width: 300px; }
            .memories { grid-template-columns: repeat(2, 1fr); }
        }
    </style>
</head>
<body>
    <!-- Starry background -->
    <div class="stars" id="stars"></div>
    
    <!-- Giant pulsing heart in center -->
    <div class="heart-center">❤️</div>
    
    <!-- Floating emojis -->
    <div class="floating-emojis" id="emoji-container"></div>
    
    <!-- Floating messages -->
    <div class="floating-message-container" id="message-container"></div>
    
    <!-- Main content -->
    <div class="container">
        <div class="header">
            <h1>For My Beloved Gloria</h1>
            <div class="anniversary">Since That Beautiful Day in June 2023</div>
        </div>
        
        <!-- Love timeline -->
        <div class="love-timeline">
            <div class="timeline-item">
                <span class="number">600+</span>
                <span class="label">Days in Love</span>
            </div>
            <div class="timeline-item">
                <span class="number">∞</span>
                <span class="label">Moments of Joy</span>
            </div>
            <div class="timeline-item">
                <span class="number">1</span>
                <span class="label">Forever to Go</span>
            </div>
        </div>
        
        <!-- Love letter -->
        <div class="love-letter">
            <div class="letter-content">
                <p>My dearest Gloria,</p>
                
                <p>From the moment our eyes met in June 2023, my world transformed into a kaleidoscope of colors I never knew existed. You are the missing piece I didn't even know I was searching for, the melody that harmonizes perfectly with the song of my heart.</p>
                
                <p>Every day with you feels like a beautiful dream I never want to wake from. Your laughter is my favorite symphony, your smile my daily sunrise, and your love the very air I breathe. In your arms, I've found a home I never knew I needed, a sanctuary where my soul feels completely at peace.</p>
                
                <p>Through seasons changing and time passing, my love for you has only deepened, growing stronger with each sunrise we share. You are my confidante, my partner in adventure, my safe harbor in stormy seas, and the greatest blessing life has ever bestowed upon me.</p>
                
                <p>As we celebrate our journey from that beautiful June day to this moment, I want you to know that my heart beats only for you. You are my yesterday, my today, and every tomorrow I could ever dream of.</p>
                
                <div class="signature">With all the love in my heart</div>
            </div>
        </div>
        
        <!-- Photo memories -->
        <div class="memories">
            <div class="memory-frame">💖</div>
            <div class="memory-frame">🌹</div>
            <div class="memory-frame">🌟</div>
            <div class="memory-frame">💫</div>
            <div class="memory-frame">🌙</div>
            <div class="memory-frame">✨</div>
        </div>
        
        <!-- Valentine question -->
        <div class="valentine-question">
            <div class="question-text">Gloria, Will You Be My Valentine?</div>
            <div class="question-subtext">Make me the happiest person in the world</div>
        </div>
        
        <!-- Interactive buttons -->
        <div class="button-container">
            <button class="btn yes-btn" id="yesBtn">
                <i class="fas fa-heart"></i> YES, FOREVER! <i class="fas fa-heart"></i>
            </button>
            <button class="btn no-btn" id="noBtn">Try to Say No</button>
        </div>
        
        <!-- Footer -->
        <div class="footer">
            <p>Every love story is beautiful, but ours is my favorite.</p>
            <p>Made with infinite love for Gloria, the woman who stole my heart in June 2023</p>
        </div>
    </div>

    <script>
        // Create starry background
        const starsContainer = document.getElementById('stars');
        for (let i = 0; i < 200; i++) {
            const star = document.createElement('div');
            star.className = 'star';
            star.style.width = Math.random() * 3 + 1 + 'px';
            star.style.height = star.style.width;
            star.style.left = Math.random() * 100 + 'vw';
            star.style.top = Math.random() * 100 + 'vh';
            star.style.animationDuration = Math.random() * 5 + 3 + 's';
            star.style.animationDelay = Math.random() * 2 + 's';
            starsContainer.appendChild(star);
        }
        
        // Create CONSTANTLY moving emojis
        const emojiContainer = document.getElementById('emoji-container');
        const emojis = ['❤️', '💖', '💕', '💘', '💝', '💞', '💓', '💗', '💟', '😍', '🥰', '🤗', '🌹', '🌸', '💐', '🌺', '🌷', '💌', '🎀', '✨', '🌟', '💫', '🥂', '🎉', '🎊', '💍', '👑', '💎'];
        
        // Create 80 emojis with constant motion
        for (let i = 0; i < 80; i++) {
            const emoji = document.createElement('div');
            emoji.className = 'emoji';
            emoji.textContent = emojis[Math.floor(Math.random() * emojis.length)];
            
            // Set random starting position
            emoji.style.left = Math.random() * 100 + 'vw';
            emoji.style.top = Math.random() * 100 + 'vh';
            
            // Random size
            emoji.style.fontSize = (Math.random() * 2 + 2) + 'rem';
            
            // Random animation properties
            const tx = Math.random() * 2 - 1; // -1 to 1
            const ty = Math.random() * 2 - 1; // -1 to 1
            emoji.style.setProperty('--tx', tx);
            emoji.style.setProperty('--ty', ty);
            
            // Random animation duration
            const duration = Math.random() * 25 + 15;
            emoji.style.animationDuration = duration + 's';
            emoji.style.animationDelay = Math.random() * 5 + 's';
            
            emojiContainer.appendChild(emoji);
        }
        
        // Create CONSTANTLY moving "Gloria be my valentine" messages
        const messageContainer = document.getElementById('message-container');
        const messageText = "Gloria be my valentine";
        
        // Create 25 floating messages
        for (let i = 0; i < 25; i++) {
            const message = document.createElement('div');
            message.className = 'floating-message';
            message.textContent = messageText;
            
            // Set random starting position
            message.style.left = Math.random() * 100 + 'vw';
            message.style.top = Math.random() * 100 + 'vh';
            
            // Random size
            message.style.fontSize = (Math.random() * 1.5 + 2) + 'rem';
            
            // Random animation properties
            const mx = Math.random() * 2 - 1; // -1 to 1
            const my = Math.random() * 2 - 1; // -1 to 1
            message.style.setProperty('--mx', mx);
            message.style.setProperty('--my', my);
            
            // Random animation duration
            const duration = Math.random() * 30 + 20;
            message.style.animationDuration = duration + 's';
            message.style.animationDelay = Math.random() * 10 + 's';
            
            messageContainer.appendChild(message);
        }
        
        // Button interactions
        const yesBtn = document.getElementById('yesBtn');
        const noBtn = document.getElementById('noBtn');
        const questionText = document.querySelector('.question-text');
        
        // YES button - Celebration!
        yesBtn.addEventListener('click', function() {
            questionText.innerHTML = "You've Made Me The Happiest! 💖 I Love You Eternally, Gloria!";
            questionText.style.animation = 'textShine 1s ease-in-out infinite alternate';
            
            // Create massive celebration
            for (let i = 0; i < 100; i++) {
                const celebrationEmoji = document.createElement('div');
                celebrationEmoji.className = 'emoji';
                celebrationEmoji.textContent = '🎉';
                celebrationEmoji.style.left = '50vw';
                celebrationEmoji.style.top = '50vh';
                celebrationEmoji.style.fontSize = (Math.random() * 3 + 2) + 'rem';
                celebrationEmoji.style.opacity = '1';
                celebrationEmoji.style.zIndex = '1000';
                celebrationEmoji.style.setProperty('--tx', Math.random() * 2 - 1);
                celebrationEmoji.style.setProperty('--ty', Math.random() * 2 - 1);
                celebrationEmoji.style.animationDuration = '3s';
                celebrationEmoji.style.animationDelay = '0s';
                document.body.appendChild(celebrationEmoji);
                
                // Remove after animation
                setTimeout(() => {
                    celebrationEmoji.remove();
                }, 3000);
            }
            
            // Change background to celebration mode
            document.body.style.background = 'linear-gradient(45deg, #ff006e, #ffbe0b, #3a86ff, #38b000)';
            document.body.style.backgroundSize = '400% 400%';
            
            // Animate background
            let angle = 0;
            const bgAnimation = setInterval(() => {
                angle = (angle + 1) % 360;
                const x = 50 + 40 * Math.cos(angle * Math.PI / 180);
                const y = 50 + 40 * Math.sin(angle * Math.PI / 180);
                document.body.style.background = `radial-gradient(circle at ${x}% ${y}%, #ff006e, #ffbe0b, #3a86ff, #38b000)`;
            }, 50);
            
            // Change button text
            yesBtn.innerHTML = '<i class="fas fa-heart"></i> I LOVE YOU TOO! <i class="fas fa-heart"></i>';
            yesBtn.style.animation = 'pulse 0.5s infinite';
            
            // Remove the No button
            noBtn.style.display = 'none';
            
            // Play romantic sound (muted by default)
            const audio = new Audio('https://assets.mixkit.co/music/preview/mixkit-romantic-sunset-687.mp3');
            audio.volume = 0.3;
            audio.loop = true;
            
            // Add music toggle
            const musicToggle = document.createElement('button');
            musicToggle.innerHTML = '<i class="fas fa-music"></i> Play Our Song';
            musicToggle.style.position = 'fixed';
            musicToggle.style.bottom = '20px';
            musicToggle.style.right = '20px';
            musicToggle.style.padding = '12px 20px';
            musicToggle.style.borderRadius = '25px';
            musicToggle.style.background = 'linear-gradient(135deg, #ff1493, #ff69b4)';
            musicToggle.style.color = 'white';
            musicToggle.style.border = 'none';
            musicToggle.style.cursor = 'pointer';
            musicToggle.style.zIndex = '1000';
            musicToggle.style.boxShadow = '0 5px 15px rgba(0,0,0,0.3)';
            musicToggle.style.fontFamily = 'inherit';
            musicToggle.style.fontSize = '1.1rem';
            document.body.appendChild(musicToggle);
            
            let isPlaying = false;
            musicToggle.addEventListener('click', function() {
                if (isPlaying) {
                    audio.pause();
                    musicToggle.innerHTML = '<i class="fas fa-music"></i> Play Our Song';
                } else {
                    audio.play().catch(e => {
                        console.log("Audio play failed:", e);
                        musicToggle.innerHTML = '<i class="fas fa-music"></i> Click to Play';
                    });
                    musicToggle.innerHTML = '<i class="fas fa-pause"></i> Pause Music';
                }
                isPlaying = !isPlaying;
            });
        });
        
        // NO button - Playful escape
        noBtn.addEventListener('mouseover', function() {
            // Move the button randomly
            const maxX = window.innerWidth - this.offsetWidth - 40;
            const maxY = window.innerHeight - this.offsetHeight - 40;
            const x = Math.random() * maxX + 20;
            const y = Math.random() * maxY + 20;
            
            this.style.position = 'fixed';
            this.style.left = x + 'px';
            this.style.top = y + 'px';
            this.style.transition = 'all 0.5s cubic-bezier(0.68, -0.55, 0.27, 1.55)';
            
            // Change text temporarily
            const originalText = this.textContent;
            this.textContent = "You can't resist me!";
            setTimeout(() => {
                this.textContent = originalText;
            }, 1000);
        });
        
        // Add a click effect to memory frames
        document.querySelectorAll('.memory-frame').forEach(frame => {
            frame.addEventListener('click', function() {
                this.style.transform = 'scale(1.15) rotate(10deg)';
                this.style.boxShadow = '0 20px 40px rgba(255, 105, 180, 0.6)';
                this.style.backgroundColor = 'rgba(255, 105, 180, 0.2)';
                
                setTimeout(() => {
                    this.style.transform = '';
                    this.style.boxShadow = '';
                    this.style.backgroundColor = '';
                }, 500);
            });
        });
        
        // Add a romantic cursor effect
        document.addEventListener('mousemove', function(e) {
            // Create a trail of hearts following cursor
            if (Math.random() > 0.7) {
                const heart = document.createElement('div');
                heart.textContent = '❤️';
                heart.style.position = 'fixed';
                heart.style.left = e.clientX + 'px';
                heart.style.top = e.clientY + 'px';
                heart.style.fontSize = '1.2rem';
                heart.style.opacity = '0.7';
                heart.style.zIndex = '100';
                heart.style.pointerEvents = 'none';
                heart.style.transform = 'translate(-50%, -50%)';
                document.body.appendChild(heart);
                
                // Animate and remove
                let opacity = 0.7;
                let size = 1.2;
                const fadeInterval = setInterval(() => {
                    opacity -= 0.05;
                    size += 0.1;
                    heart.style.opacity = opacity;
                    heart.style.fontSize = size + 'rem';
                    
                    if (opacity <= 0) {
                        clearInterval(fadeInterval);
                        heart.remove();
                    }
                }, 50);
            }
        });
    </script>
</body>
</html>
