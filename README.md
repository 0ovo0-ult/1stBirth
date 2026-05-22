# 1stBirth
"Children_go_downstairs"
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <title>小朋友下樓梯 - Fixed Restart</title>
    <style>
        body { 
            background: #1a1a1a; display: flex; flex-direction: column; 
            align-items: center; color: white; font-family: sans-serif; margin: 0; 
        }
        .ui-container {
            margin-top: 20px; padding: 10px 20px; background: #333;
            border-radius: 10px; display: flex; gap: 30px; font-size: 20px;
        }
        canvas { 
            background: #f0f0f0; border: 8px solid #444; 
            margin-top: 15px; cursor: pointer;
        }
        span { color: #ffeb3b; font-weight: bold; }
        .hint { margin-top: 10px; color: #888; }
    </style>
</head>
<body>

    <div class="ui-container">
        <div>層數: <span id="level">0</span></div>
        <div>血量: <span id="hp">10</span></div>
    </div>

    <canvas id="gameCanvas" width="400" height="600"></canvas>
    <div class="hint">使用 ⬅️ ➡️ 方向鍵移動 | 點擊畫布重啟</div>

<script>
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
const levelDisp = document.getElementById('level');
const hpDisp = document.getElementById('hp');

// 遊戲狀態開關
let isStarted = false;
let gameActive = false;

// 遊戲數據
let score, hp, player, platforms;
const GRAVITY = 0.4;
const SCROLL_SPEED = 2.2;
const keys = {};

function initGame() {
    score = 0;
    hp = 10;
    gameActive = true;
    isStarted = true;
    
    player = {
        x: 200, y: 150,
        w: 26, h: 26,
        vx: 0, vy: 0,
        speed: 5
    };

    platforms = [];
    for(let i = 0; i < 7; i++) {
        platforms.push(createPlatform(150 + i * 90, i === 0 ? 'NORMAL' : null));
    }
}

function createPlatform(y, type = null) {
    const types = ['NORMAL', 'SPIKE', 'SPRING', 'LEFT', 'RIGHT'];
    return {
        x: Math.random() * (canvas.width - 75),
        y: y,
        w: 75, h: 15,
        type: type || types[Math.floor(Math.random() * types.length)]
    };
}

// 監聽鍵盤
window.addEventListener('keydown', e => keys[e.code] = true);
window.addEventListener('keyup', e => keys[e.code] = false);

// 重要：修復點擊重啟邏輯
canvas.addEventListener('mousedown', function(e) {
    if (!gameActive) {
        initGame();
    }
});

function update() {
    if (!gameActive) return;

    if (keys['ArrowLeft']) player.vx = -player.speed;
    else if (keys['ArrowRight']) player.vx = player.speed;
    else player.vx = 0;
    
    player.x += player.vx;
    player.vy += GRAVITY;
    player.y += player.vy;

    // 邊界限制
    if (player.x < 0) player.x = 0;
    if (player.x + player.w > canvas.width) player.x = canvas.width - player.w;

    platforms.forEach((p, index) => {
        p.y -= SCROLL_SPEED;

        // 碰撞檢測
        if (player.vy > 0 && 
            player.x + player.w > p.x && 
            player.x < p.x + p.w &&
            player.y + player.h > p.y && 
            player.y + player.h < p.y + p.h + player.vy + SCROLL_SPEED) {
            
            player.y = p.y - player.h;
            player.vy = 0;

            if (p.type === 'SPIKE') hp -= 0.1;
            else if (p.type === 'SPRING') player.vy = -13;
            else if (p.type === 'LEFT') player.x -= 2.5;
            else if (p.type === 'RIGHT') player.x += 2.5;
        }

        if (p.y + p.h < 0) {
            platforms[index] = createPlatform(canvas.height);
            score++;
            if (score % 10 === 0 && hp < 10) hp = Math.min(10, hp + 1);
        }
    });

    if (player.y < 20) { hp -= 0.15; player.y = 25; player.vy = 4; }
    if (player.y > canvas.height || hp <= 0) gameActive = false;

    levelDisp.innerText = score;
    hpDisp.innerText = Math.ceil(hp);
}

function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    if (!isStarted) {
        // 初始畫面
        ctx.fillStyle = "rgba(0,0,0,0.5)";
        ctx.fillRect(0, 0, canvas.width, canvas.height);
        ctx.fillStyle = "black";
        ctx.font = "bold 30px Arial";
        ctx.textAlign = "center";
        ctx.fillText("小朋友下樓梯", canvas.width/2, 250);
        ctx.font = "20px Arial";
        ctx.fillText("點擊畫面開始遊戲", canvas.width/2, 320);
        requestAnimationFrame(draw);
        return;
    }

    // 畫針刺頂棚
    ctx.fillStyle = "#555";
    for(let i=0; i<canvas.width; i+=20) {
        ctx.beginPath(); ctx.moveTo(i, 0); ctx.lineTo(i+10, 20); ctx.lineTo(i+20, 0); ctx.fill();
    }

    // 畫階梯
    platforms.forEach(p => {
        switch(p.type) {
            case 'NORMAL': ctx.fillStyle = '#4CAF50'; break;
            case 'SPIKE': ctx.fillStyle = '#E91E63'; break;
            case 'SPRING': ctx.fillStyle = '#FFC107'; break;
            case 'LEFT': ctx.fillStyle = '#03A9F4'; break;
            case 'RIGHT': ctx.fillStyle = '#9C27B0'; break;
        }
        ctx.fillRect(p.x, p.y, p.w, p.h);
        if(p.type === 'SPIKE') {
            ctx.fillStyle = 'black';
            for(let j=2; j<p.w; j+=10) ctx.fillRect(p.x + j, p.y - 2, 4, 4);
        }
    });

    // 畫玩家
    ctx.fillStyle = "#2196F3";
    ctx.fillRect(player.x, player.y, player.w, player.h);

    if (!gameActive) {
        ctx.fillStyle = "rgba(0, 0, 0, 0.8)";
        ctx.fillRect(0, 0, canvas.width, canvas.height);
        ctx.textAlign = "center";
        ctx.fillStyle = "white";
        ctx.font = "bold 40px Arial";
        ctx.fillText("GAME OVER", canvas.width/2, canvas.height/2 - 20);
        ctx.font = "20px Arial";
        ctx.fillText("得分: " + score + " 層", canvas.width/2, canvas.height/2 + 30);
        ctx.fillStyle = "#4CAF50";
        ctx.fillText("點擊畫布重新開始", canvas.width/2, canvas.height/2 + 80);
    }

    update();
    requestAnimationFrame(draw);
}

// 開始渲染循環
draw();

</script>
</body>
</html>
