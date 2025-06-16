Welcome to the NNN wiki!
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>لعبة التعبان المتطورة - حمزة شديتك غنحويك</title>
    <style>
        body {
            font-family: 'Tajawal', Arial, sans-serif;
            background-color: #1a1a1a;
            color: #fff;
            text-align: center;
            margin: 0;
            padding: 20px;
            overflow: hidden;
        }
        
        .game-header {
            margin-bottom: 20px;
        }
        
        .logo {
            font-size: 2.5rem;
            color: #ff5722;
            text-shadow: 0 0 10px rgba(255, 87, 34, 0.7);
            margin-bottom: 10px;
        }
        
        .game-container {
            position: relative;
            max-width: 600px;
            margin: 0 auto;
            background-color: #222;
            border-radius: 10px;
            padding: 20px;
            box-shadow: 0 0 20px rgba(0,0,0,0.5);
        }
        
        canvas {
            background-color: #111;
            border-radius: 5px;
            display: block;
            margin: 0 auto;
            box-shadow: inset 0 0 10px rgba(0,0,0,0.5);
        }
        
        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin: 20px 0;
        }
        
        button {
            background-color: #ff5722;
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 50px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            transition: all 0.3s;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            position: relative;
            overflow: hidden;
        }
        
        button:hover {
            background-color: #e64a19;
            transform: translateY(-2px);
            box-shadow: 0 6px 8px rgba(0,0,0,0.2);
        }
        
        button:active {
            transform: translateY(1px);
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }
        
        button::after {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 5px;
            height: 5px;
            background: rgba(255, 255, 255, 0.5);
            opacity: 0;
            border-radius: 100%;
            transform: scale(1, 1) translate(-50%);
            transform-origin: 50% 50%;
        }
        
        button:focus:not(:active)::after {
            animation: ripple 0.6s ease-out;
        }
        
        @keyframes ripple {
            0% {
                transform: scale(0, 0);
                opacity: 0.5;
            }
            100% {
                transform: scale(20, 20);
                opacity: 0;
            }
        }
        
        .score-container {
            display: flex;
            justify-content: space-between;
            margin-bottom: 20px;
            font-size: 1.2rem;
        }
        
        .score-box {
            background-color: #333;
            padding: 10px 20px;
            border-radius: 5px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }
        
        .mobile-controls {
            display: none;
            grid-template-columns: repeat(3, 1fr);
            gap: 10px;
            margin-top: 20px;
        }
        
        .mobile-btn {
            background-color: #333;
            color: white;
            border: none;
            padding: 20px;
            border-radius: 50%;
            font-size: 20px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            transition: all 0.2s;
        }
        
        .mobile-btn:active {
            background-color: #ff5722;
            transform: scale(0.95);
        }
        
        .powerups {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin-top: 20px;
            flex-wrap: wrap;
        }
        
        .powerup {
            background-color: #333;
            padding: 8px 15px;
            border-radius: 20px;
            font-size: 0.9rem;
            display: flex;
            align-items: center;
            gap: 5px;
        }
        
        .powerup i {
            color: #ffc107;
        }
        
        .game-over {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.8);
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 10;
            border-radius: 10px;
        }
        
        .game-over h2 {
            color: #ff5722;
            font-size: 2.5rem;
            margin-bottom: 20px;
            text-shadow: 0 0 10px rgba(255, 87, 34, 0.7);
        }
        
        .game-over p {
            font-size: 1.2rem;
            margin-bottom: 30px;
        }
        
        .confetti {
            position: absolute;
            width: 10px;
            height: 10px;
            background-color: #f00;
            border-radius: 50%;
            pointer-events: none;
        }
        
        @media (max-width: 600px) {
            .mobile-controls {
                display: grid;
            }
            
            .logo {
                font-size: 2rem;
            }
        }
    </style>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700&display=swap" rel="stylesheet">
</head>
<body>
    <div class="game-header">
        <div class="logo">لعبة التعبان 🐍</div>
    </div>
    
    <div class="game-container">
        <div class="score-container">
            <div class="score-box">النقاط: <span id="score">0</span></div>
            <div class="score-box">الرقم القياسي: <span id="high-score">0</span></div>
        </div>
        
        <canvas id="gameCanvas" width="400" height="400"></canvas>
        
        <div class="powerups">
            <div class="powerup">
                <i class="fas fa-bolt"></i> <span id="speed-count">0</span>
            </div>
            <div class="powerup">
                <i class="fas fa-shield-alt"></i> <span id="shield-count">0</span>
            </div>
            <div class="powerup">
                <i class="fas fa-star"></i> <span id="bonus-count">0</span>
            </div>
        </div>
        
        <div class="controls">
            <button id="startBtn"><i class="fas fa-play"></i> بدء اللعبة</button>
            <button id="pauseBtn"><i class="fas fa-pause"></i> إيقاف مؤقت</button>
            <button id="resetBtn"><i class="fas fa-redo"></i> إعادة تشغيل</button>
        </div>
        
        <div class="mobile-controls">
            <div></div>
            <button class="mobile-btn" id="upBtn"><i class="fas fa-arrow-up"></i></button>
            <div></div>
            <button class="mobile-btn" id="leftBtn"><i class="fas fa-arrow-left"></i></button>
            <button class="mobile-btn" id="downBtn"><i class="fas fa-arrow-down"></i></button>
            <button class="mobile-btn" id="rightBtn"><i class="fas fa-arrow-right"></i></button>
        </div>
        
        <div class="game-over" id="gameOver">
            <h2>انتهت اللعبة!</h2>
            <p>النقاط: <span id="final-score">0</span></p>
            <button id="restartBtn"><i class="fas fa-redo"></i> لعب مرة أخرى</button>
        </div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const canvas = document.getElementById('gameCanvas');
            const ctx = canvas.getContext('2d');
            const scoreElement = document.getElementById('score');
            const highScoreElement = document.getElementById('high-score');
            const finalScoreElement = document.getElementById('final-score');
            const startBtn = document.getElementById('startBtn');
            const pauseBtn = document.getElementById('pauseBtn');
            const resetBtn = document.getElementById('resetBtn');
            const restartBtn = document.getElementById('restartBtn');
            const gameOverScreen = document.getElementById('gameOver');
            
            // أزرار التحكم للهواتف
            const upBtn = document.getElementById('upBtn');
            const downBtn = document.getElementById('downBtn');
            const leftBtn = document.getElementById('leftBtn');
            const rightBtn = document.getElementById('rightBtn');
            
            // عدادات الباور-أب
            const speedCount = document.getElementById('speed-count');
            const shieldCount = document.getElementById('shield-count');
            const bonusCount = document.getElementById('bonus-count');
            
            // إعدادات اللعبة
            const box = 20;
            let snake = [];
            let food = {};
            let powerups = [];
            let d = null;
            let nextD = null;
            let game = null;
            let score = 0;
            let highScore = localStorage.getItem('snakeHighScore') || 0;
            let isPaused = false;
            let gameSpeed = 100;
            let hasShield = false;
            let shieldTimer = null;
            let isGameOver = false;
            
            // الباور-أب المتاحة
            const POWERUP_TYPES = {
                SPEED: { icon: '⚡', color: '#FFC107', duration: 10000 },
                SHIELD: { icon: '🛡️', color: '#2196F3', duration: 15000 },
                BONUS: { icon: '🌟', color: '#FF5722', duration: 0 }
            };
            
            // عدادات الباور-أب
            let powerupCounts = {
                speed: 0,
                shield: 0,
                bonus: 0
            };
            
            // تحديث الرقم القياسي
            highScoreElement.textContent = highScore;
            
            // بدء اللعبة
            function startGame() {
                snake = [
                    {x: 9 * box, y: 9 * box}
                ];
                generateFood();
                generatePowerup();
                d = null;
                nextD = null;
                score = 0;
                scoreElement.textContent = score;
                powerups = [];
                isGameOver = false;
                gameSpeed = 100;
                hasShield = false;
                
                if (game) clearInterval(game);
                game = setInterval(draw, gameSpeed);
                
                isPaused = false;
                pauseBtn.innerHTML = '<i class="fas fa-pause"></i> إيقاف مؤقت';
                gameOverScreen.style.display = 'none';
                
                // إخفاء كل الكونفيتي
                document.querySelectorAll('.confetti').forEach(el => el.remove());
            }
            
            // إنشاء الطعام
            function generateFood() {
                food = {
                    x: Math.floor(Math.random() * 20) * box,
                    y: Math.floor(Math.random() * 20) * box,
                    color: getRandomColor(),
                    isBonus: Math.random() < 0.1 // 10% chance for bonus food
                };
                
                // تأكد من أن الطعام لا يظهر فوق الثعبان أو الباور-أب
                for (let i = 0; i < snake.length; i++) {
                    if (food.x === snake[i].x && food.y === snake[i].y) {
                        generateFood();
                        return;
                    }
                }
                
                for (let i = 0; i < powerups.length; i++) {
                    if (food.x === powerups[i].x && food.y === powerups[i].y) {
                        generateFood();
                        return;
                    }
                }
            }
            
            // إنشاء باور-أب
            function generatePowerup() {
                if (powerups.length >= 2 || Math.random() < 0.7) return; // 30% chance to spawn
                
                const types = Object.keys(POWERUP_TYPES);
                const type = types[Math.floor(Math.random() * types.length)];
                
                const powerup = {
                    x: Math.floor(Math.random() * 20) * box,
                    y: Math.floor(Math.random() * 20) * box,
                    type: type,
                    icon: POWERUP_TYPES[type].icon,
                    color: POWERUP_TYPES[type].color,
                    createdAt: Date.now()
                };
                
                // تأكد من أن الباور-أب لا يظهر فوق الثعبان أو الطعام
                for (let i = 0; i < snake.length; i++) {
                    if (powerup.x === snake[i].x && powerup.y === snake[i].y) {
                        return generatePowerup();
                    }
                }
                
                if (powerup.x === food.x && powerup.y === food.y) {
                    return generatePowerup();
                }
                
                powerups.push(powerup);
                
                // إزالة الباور-أب بعد 10 ثواني إذا لم يتم جمعها
                setTimeout(() => {
                    const index = powerups.findIndex(p => 
                        p.x === powerup.x && p.y === powerup.y && p.type === powerup.type
                    );
                    if (index !== -1) {
                        powerups.splice(index, 1);
                    }
                }, 10000);
            }
            
            // رسم اللعبة
            function draw() {
                // مسح اللوحة
                ctx.fillStyle = '#111';
                ctx.fillRect(0, 0, canvas.width, canvas.height);
                
                // رسم الثعبان
                for (let i = 0; i < snake.length; i++) {
                    ctx.fillStyle = (i === 0) ? 
                        (hasShield ? '#2196F3' : '#4CAF50') : 
                        (hasShield ? '#64B5F6' : '#81C784');
                    
                    ctx.fillRect(snake[i].x, snake[i].y, box, box);
                    
                    // تأثيرات خاصة للرأس
                    if (i === 0) {
                        ctx.strokeStyle = hasShield ? '#BBDEFB' : '#E8F5E9';
                        ctx.lineWidth = 2;
                        ctx.strokeRect(snake[i].x, snake[i].y, box, box);
                        
                        // رسم العيون إذا كان الرأس
                        ctx.fillStyle = 'white';
                        ctx.beginPath();
                        
                        if (d === 'RIGHT' || !d) {
                            ctx.arc(snake[i].x + 14, snake[i].y + 6, 3, 0, Math.PI * 2);
                            ctx.arc(snake[i].x + 14, snake[i].y + 14, 3, 0, Math.PI * 2);
                        } else if (d === 'LEFT') {
                            ctx.arc(snake[i].x + 6, snake[i].y + 6, 3, 0, Math.PI * 2);
                            ctx.arc(snake[i].x + 6, snake[i].y + 14, 3, 0, Math.PI * 2);
                        } else if (d === 'UP') {
                            ctx.arc(snake[i].x + 6, snake[i].y + 6, 3, 0, Math.PI * 2);
                            ctx.arc(snake[i].x + 14, snake[i].y + 6, 3, 0, Math.PI * 2);
                        } else if (d === 'DOWN') {
                            ctx.arc(snake[i].x + 6, snake[i].y + 14, 3, 0, Math.PI * 2);
                            ctx.arc(snake[i].x + 14, snake[i].y + 14, 3, 0, Math.PI * 2);
                        }
                        
                        ctx.fill();
                    }
                }
                
                // رسم الطعام
                ctx.fillStyle = food.isBonus ? '#FFC107' : food.color;
                ctx.beginPath();
                ctx.arc(food.x + box/2, food.y + box/2, box/2 - 2, 0, Math.PI * 2);
                ctx.fill();
                
                // تأثير توهج للطعام البونص
                if (food.isBonus) {
                    ctx.shadowColor = '#FFC107';
                    ctx.shadowBlur = 15;
                    ctx.beginPath();
                    ctx.arc(food.x + box/2, food.y + box/2, box/3, 0, Math.PI * 2);
                    ctx.fill();
                    ctx.shadowBlur = 0;
                }
                
                // رسم الباور-أب
                powerups.forEach(powerup => {
                    ctx.fillStyle = powerup.color;
                    ctx.font = '18px Arial';
                    ctx.textAlign = 'center';
                    ctx.textBaseline = 'middle';
                    ctx.fillText(powerup.icon, powerup.x + box/2, powerup.y + box/2);
                    
                    // تأثير توهج
                    ctx.shadowColor = powerup.color;
                    ctx.shadowBlur = 10;
                    ctx.fillText(powerup.icon, powerup.x + box/2, powerup.y + box/2);
                    ctx.shadowBlur = 0;
                });
                
                // موضع رأس الثعبان
                if (nextD) {
                    d = nextD;
                    nextD = null;
                }
                
                let snakeX = snake[0].x;
                let snakeY = snake[0].y;
                
                // تغيير الاتجاه
                if (d === 'RIGHT') snakeX += box;
                if (d === 'LEFT') snakeX -= box;
                if (d === 'UP') snakeY -= box;
                if (d === 'DOWN') snakeY += box;
                
                // إذا اصطدم بالطعام
                if (snakeX === food.x && snakeY === food.y) {
                    // زيادة النقاط
                    const points = food.isBonus ? 5 : 1;
                    score += points;
                    scoreElement.textContent = score;
                    
                    // تأثيرات عند الأكل
                    if (food.isBonus) {
                        createParticles(food.x, food.y, '#FFC107', 15);
                        powerupCounts.bonus++;
                        bonusCount.textContent = powerupCounts.bonus;
                    } else {
                        createParticles(food.x, food.y, food.color, 10);
                    }
                    
                    generateFood();
                    
                    // زيادة السرعة كل 5 نقاط
                    if (score % 5 === 0 && gameSpeed > 50) {
                        gameSpeed -= 5;
                        clearInterval(game);
                        game = setInterval(draw, gameSpeed);
                    }
                } else {
                    // إزالة الذيل إذا لم يأكل
                    snake.pop();
                }
                
                // التحقق من جمع الباور-أب
                powerups.forEach((powerup, index) => {
                    if (snakeX === powerup.x && snakeY === powerup.y) {
                        activatePowerup(powerup.type);
                        powerups.splice(index, 1);
                        createParticles(powerup.x, powerup.y, powerup.color, 20);
                        generatePowerup();
                    }
                });
                
                // إضافة رأس جديد
                const newHead = {
                    x: snakeX,
                    y: snakeY
                };
                
                // اكتشاف الاصطدام
                if (
                    snakeX < 0 || snakeY < 0 ||
                    snakeX >= canvas.width || snakeY >= canvas.height ||
                    (!hasShield && collision(newHead, snake))
                ) {
                    if (hasShield) {
                        // تأثير الدرع الواقي
                        hasShield = false;
                        createParticles(snakeX, snakeY, '#2196F3', 30);
                        
                        // عكس اتجاه الثعبان
                        if (d === 'RIGHT') snakeX -= box * 2;
                        if (d === 'LEFT') snakeX += box * 2;
                        if (d === 'UP') snakeY += box * 2;
                        if (d === 'DOWN') snakeY -= box * 2;
                        
                        newHead.x = snakeX;
                        newHead.y = snakeY;
                        snake.unshift(newHead);
                        snake.pop();
                        return;
                    } else {
                        gameOver();
                        return;
                    }
                }
                
                snake.unshift(newHead);
            }
            
            // تفعيل الباور-أب
            function activatePowerup(type) {
                switch(type) {
                    case 'SPEED':
                        // زيادة السرعة
                        gameSpeed = Math.max(50, gameSpeed - 20);
                        clearInterval(game);
                        game = setInterval(draw, gameSpeed);
                        
                        powerupCounts.speed++;
                        speedCount.textContent = powerupCounts.speed;
                        break;
                        
                    case 'SHIELD':
                        // تفعيل الدرع
                        hasShield = true;
                        if (shieldTimer) clearTimeout(shieldTimer);
                        shieldTimer = setTimeout(() => {
                            hasShield = false;
                            createParticles(snake[0].x, snake[0].y, '#2196F3', 20);
                        }, POWERUP_TYPES.SHIELD.duration);
                        
                        powerupCounts.shield++;
                        shieldCount.textContent = powerupCounts.shield;
                        break;
                        
                    case 'BONUS':
                        // نقاط إضافية
                        score += 3;
                        scoreElement.textContent = score;
                        
                        powerupCounts.bonus++;
                        bonusCount.textContent = powerupCounts.bonus;
                        break;
                }
            }
            
            // إنشاء تأثيرات الجسيمات
            function createParticles(x, y, color, count) {
                for (let i = 0; i < count; i++) {
                    const particle = document.createElement('div');
                    particle.className = 'confetti';
                    particle.style.left = (x + box/2) + 'px';
                    particle.style.top = (y + box/2) + 'px';
                    particle.style.backgroundColor = color;
                    
                    // أحجام وأشكال عشوائية
                    const size = Math.random() * 8 + 4;
                    particle.style.width = size + 'px';
                    particle.style.height = size + 'px';
                    
                    if (Math.random() > 0.5) {
                        particle.style.borderRadius = '50%';
                    }
                    
                    // سرعات واتجاهات عشوائية
                    const angle = Math.random() * Math.PI * 2;
                    const velocity = Math.random() * 5 + 2;
                    const vx = Math.cos(angle) * velocity;
                    const vy = Math.sin(angle) * velocity;
                    
                    document.body.appendChild(particle);
                    
                    // تحريك الجسيمات
                    let posX = x + box/2;
                    let posY = y + box/2;
                    let opacity = 1;
                    
                    const animate = () => {
                        posX += vx;
                        posY += vy;
                        opacity -= 0.02;
                        
                        particle.style.left = posX + 'px';
                        particle.style.top = posY + 'px';
                        particle.style.opacity = opacity;
                        
                        if (opacity > 0) {
                            requestAnimationFrame(animate);
                        } else {
                            particle.remove();
                        }
                    };
                    
                    requestAnimationFrame(animate);
                }
            }
            
            // نهاية اللعبة
            function gameOver() {
                clearInterval(game);
                isGameOver = true;
                
                // تحديث الرقم القياسي
                if (score > highScore) {
                    highScore = score;
                    highScoreElement.textContent = highScore;
                    localStorage.setItem('snakeHighScore', highScore);
                    
                    // تأثير احتفالي للرقم القياسي الجديد
                    for (let i = 0; i < 100; i++) {
                        setTimeout(() => {
                            createParticles(
                                Math.random() * canvas.width, 
                                Math.random() * canvas.height,
                                getRandomColor(),
                                1
                            );
                        }, i * 30);
                    }
                }
                
                finalScoreElement.textContent = score;
                gameOverScreen.style.display = 'flex';
                
                // تأثير اهتزاز
                gameOverScreen.style.animation = 'shake 0.5s';
                setTimeout(() => {
                    gameOverScreen.style.animation = '';
                }, 500);
            }
            
            // اكتشاف الاصطدام بالجسم
            function collision(head, array) {
                for (let i = 0; i < array.length; i++) {
                    if (head.x === array[i].x && head.y === array[i].y) {
                        return true;
                    }
                }
                return false;
            }
            
            // توليد لون عشوائي
            function getRandomColor() {
                const colors = [
                    '#FF5252', '#FF4081', '#E040FB', '#7C4DFF',
                    '#536DFE', '#448AFF', '#40C4FF', '#18FFFF',
                    '#64FFDA', '#69F0AE', '#B2FF59', '#EEFF41',
                    '#FFFF00', '#FFD740', '#FFAB40', '#FF6E40'
                ];
                return colors[Math.floor(Math.random() * colors.length)];
            }
            
            // أحداث الأزرار
            startBtn.addEventListener('click', () => {
                if (isGameOver) {
                    startGame();
                } else if (!game) {
                    startGame();
                }
            });
            
            pauseBtn.addEventListener('click', () => {
                if (game && !isPaused) {
                    clearInterval(game);
                    game = null;
                    isPaused = true;
                    pauseBtn.innerHTML = '<i class="fas fa-play"></i> استئناف';
                } else if (isPaused) {
                    game = setInterval(draw, gameSpeed);
                    isPaused = false;
                    pauseBtn.innerHTML = '<i class="fas fa-pause"></i> إيقاف مؤقت';
                }
            });
            
            resetBtn.addEventListener('click', startGame);
            restartBtn.addEventListener('click', startGame);
            
            // أحداث التحكم للهواتف
            upBtn.addEventListener('click', () => { if (d !== 'DOWN') nextD = 'UP'; });
            downBtn.addEventListener('click', () => { if (d !== 'UP') nextD = 'DOWN'; });
            leftBtn.addEventListener('click', () => { if (d !== 'RIGHT') nextD = 'LEFT'; });
            rightBtn.addEventListener('click', () => { if (d !== 'LEFT') nextD = 'RIGHT'; });
            
            // استماع لأحداث لوحة المفاتيح
            document.addEventListener('keydown', (e) => {
                if (isPaused || isGameOver) return;
                
                const key = e.keyCode;
                
                if (key === 37 && d !== 'RIGHT') nextD = 'LEFT';
                else if (key === 38 && d !== 'DOWN') nextD = 'UP';
                else if (key === 39 && d !== 'LEFT') nextD = 'RIGHT';
                else if (key === 40 && d !== 'UP') nextD = 'DOWN';
                else if (key === 32) { // مسافة للإيقاف المؤقت
                    if (game && !isPaused) {
                        clearInterval(game);
                        game = null;
                        isPaused = true;
                        pauseBtn.innerHTML = '<i class="fas fa-play"></i> استئناف';
                    } else if (isPaused) {
                        game = setInterval(draw, gameSpeed);
                        isPaused = false;
                        pauseBtn.innerHTML = '<i class="fas fa-pause"></i> إيقاف مؤقت';
                    }
                }
            });
            
            // بدء اللعبة تلقائياً
            startGame();
        });
    </script>
</body>
</html>