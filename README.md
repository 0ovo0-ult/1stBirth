# 1stBirth
"Children_go_downstairs"
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Children Go Downstairs (NS-Shaft)</title>
    <style>
        body {
            background-color: #222;
            color: #fff;
            font-family: Arial, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
            overflow: hidden;
        }
        #game-container {
            position: relative;
        }
        canvas {
            background-color: #333;
            border: 4px solid #fff;
            display: block;
        }
        #ui {
            display: flex;
            justify-content: space-between;
            width: 400px;
            font-size: 18px;
            margin-bottom: 10px;
            font-weight: bold;
        }
        #game-over-screen {
            display: none;
            position: absolute;
            top: 0;
            left: 0;
            width: 400px;
            height: 600px;
            background: rgba(0, 0, 0, 0.8);
            flex-direction: column;
            align-items: center;
            justify-content: center;
        }
        button {
            padding: 10px 20px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            background-color: #4CAF50;
            color: white;
            border: none;
            border-radius: 5px;
            margin-top: 20px;
        }
        button:hover {
            background-color: #45a049;
        }
    </style>
</head>
<body>

    <div id="ui">
        <div>HP: <span id="hp-display">100</span>%</div>
        <div>Floor: B<span id="floor-display">1</span></div>
    </div>

    <div id="game-container">
        <canvas id="gameCanvas" width="400" height="600"></canvas>
        <div id="game-over-screen">
            <h1 style="color: #ff4d4d; margin: 0;">GAME OVER</h1>
            <p id="final-score" style="font-size: 20px; margin: 10px 0;"></p>
            <button onclick="resetGame()">Play Again</button>
        </div>
    </div>

    <script>
        const canvas = document.getElementById("gameCanvas");
        const ctx = canvas.getContext("2d");
        const hpDisplay = document.getElementById("hp-display");
        const floorDisplay = document.getElementById("floor-display");
        const gameOverScreen = document.getElementById("game-over-screen");
        const finalScoreText = document.getElementById("final-score");

        // Game Constants & Variables
        const GRAVITY = 0.4;
        let scrollSpeed = 1.5;
        let gameInterval;
        let isGameOver = false;

        let player = {
            x: 200,
            y: 150,
            width: 20,
            height: 20,
            vx: 0,
            vy: 0,
            speed: 5,
            hp: 100,
            maxHp: 100,
            onPlatform: false
        };

        let keys = { left: false, right: false };
        let platforms = [];
        let highestFloorReached = 1;
        let platformIdCounter = 0;

        // Platform Types
        const TYPES = {
            NORMAL: 'normal',
            SPIKE: 'spike',
            SPRING: 'spring'
        };

        // Event Listeners
        window.addEventListener("keydown", (e) => {
            if (e.key === "ArrowLeft" || e.key === "a" || e.key === "A") keys.left = true;
            if (e.key === "ArrowRight" || e.key === "d" || e.key === "D") keys.right = true;
        });

        window.addEventListener("keyup", (e) => {
            if (e.key === "ArrowLeft" || e.key === "a" || e.key === "A") keys.left = false;
            if (e.key === "ArrowRight" || e.key === "d" || e.key === "D") keys.right = false;
        });

        // Generate a single platform
        function createPlatform(y, type = null) {
            const width = 70;
            const height = 15;
            const x = Math.random() * (canvas.width - width);
            
            if (!type) {
                const rand = Math.random();
                if (rand < 0.6) type = TYPES.NORMAL;
                else if (rand < 0.85) type = TYPES.SPIKE;
                else type = TYPES.SPRING;
            }

            platformIdCounter++;
            return { id: platformIdCounter, x, y, width, height, type, floor: 0 };
        }

        // Initialize/Reset Game
        function resetGame() {
            isGameOver = false;
            gameOverScreen.style.display = "none";
            player.x = 200;
            player.y = 100;
            player.vx = 0;
            player.vy = 0;
            player.hp = 100;
            highestFloorReached = 1;
            scrollSpeed = 1.5;
            platformIdCounter = 0;

            platforms = [];
            // Create initial safe starting platform
            platforms.push({ id: 0, x: 160, y: 200, width: 80, height: 15, type: TYPES.NORMAL, floor: 1 });
            
            // Populate initial screen with platforms
            for (let i = 1; i < 6; i++) {
                let plat = createPlatform(200 + i * 90);
                plat.floor = i + 1;
                platforms.push(plat);
            }

            if (gameInterval) clearInterval(gameInterval);
            gameInterval = setInterval(update, 1000 / 60); // 60 FPS
        }

        // Main game loop update logic
        function update() {
            if (isGameOver) return;

            // 1. Scroll everything upwards
            platforms.forEach(p => p.y -= scrollSpeed);
            player.y -= scrollSpeed;

            // Increase speed slightly over time to make it harder
            scrollSpeed += 0.0003;

            // 2. Player Movement
            if (keys.left) player.vx = -player.speed;
            else if (keys.right) player.vx = player.speed;
            else player.vx = 0;

            player.vy += GRAVITY;
            player.x += player.vx;
            player.y += player.vy;

            // Screen boundaries (horizontal)
            if (player.x < 0) player.x = 0;
            if (player.x + player.width > canvas.width) player.x = canvas.width - player.width;

            // 3. Platform Collision & Spawning
            player.onPlatform = false;
            let currentPlatformUnderPlayer = null;

            platforms.forEach(p => {
                // AABB Collision detection + checking if player is falling onto the top of the platform
                if (player.x + player.width > p.x &&
                    player.x < p.x + p.width &&
                    player.y + player.height >= p.y &&
                    player.y + player.height - player.vy <= p.y + 6 && // threshold to prevent clipping through
                    player.vy >= 0) {
                    
                    player.onPlatform = true;
                    currentPlatformUnderPlayer = p;
                    player.vy = 0;
                    player.y = p.y - player.height; // Snap to top of platform
                }
            });

            // Handle unique platform actions
            if (player.onPlatform && currentPlatformUnderPlayer) {
                if (currentPlatformUnderPlayer.floor > highestFloorReached) {
                    highestFloorReached = currentPlatformUnderPlayer.floor;
                }

                if (currentPlatformUnderPlayer.type === TYPES.SPIKE) {
                    player.hp -= 0.5; // Damage over time while standing on spikes
                } else if (currentPlatformUnderPlayer.type === TYPES.SPRING) {
                    player.vy = -10; // Bounce up!
                    player.onPlatform = false;
                }
            }

            // 4. Ceiling & Floor damage triggers
            // Ceiling spikes
            if (player.y <= 20) {
                player.y = 21;
                player.vy = 1; // bounce down a bit
                player.hp -= 15; // heavy penalty for touching the ceiling spikes
            }

            // Fall off the bottom
            if (player.y > canvas.height) {
                endGame();
            }

            if (player.hp <= 0) {
                player.hp = 0;
                endGame();
            }

            // Manage platforms array (remove off-screen, add new ones at bottom)
            if (platforms[0] && platforms[0].y + platforms[0].height < 0) {
                platforms.shift();
            }

            let lowestPlatform = platforms[platforms.length - 1];
            if (lowestPlatform && lowestPlatform.y < canvas.height - 40) {
                let nextFloor = lowestPlatform.floor + 1;
                let newPlat = createPlatform(canvas.height + Math.random() * 20);
                newPlat.floor = nextFloor;
                platforms.push(newPlat);
            }

            // Update UI
            hpDisplay.innerText = Math.ceil(player.hp);
            floorDisplay.innerText = highestFloorReached;

            // 5. Rendering
            draw();
        }

        // Render functions
        function draw() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            // Draw ceiling spikes
            ctx.fillStyle = "#888";
            let spikeWidth = 20;
            for (let i = 0; i < canvas.width; i += spikeWidth) {
                ctx.beginPath();
                ctx.moveTo(i, 0);
                ctx.lineTo(i + spikeWidth / 2, 20);
                ctx.lineTo(i + spikeWidth, 0);
                ctx.fill();
            }

            // Draw Platforms
            platforms.forEach(p => {
                if (p.type === TYPES.NORMAL) {
                    ctx.fillStyle = "#4a90e2"; // Soft Blue
                    ctx.fillRect(p.x, p.y, p.width, p.height);
                } 
                else if (p.type === TYPES.SPIKE) {
                    ctx.fillStyle = "#e74c3c"; // Red base
                    ctx.fillRect(p.x, p.y + 5, p.width, p.height - 5);
                    // Add spikes on top
                    ctx.fillStyle = "#c0392b";
                    for (let sx = p.x; sx < p.x + p.width; sx += 10) {
                        ctx.beginPath();
                        ctx.moveTo(sx, p.y + 5);
                        ctx.lineTo(sx + 5, p.y);
                        ctx.lineTo(sx + 10, p.y + 5);
                        ctx.fill();
                    }
                } 
                else if (p.type === TYPES.SPRING) {
                    ctx.fillStyle = "#f1c40f"; // Yellow base
                    ctx.fillRect(p.x, p.y + 7, p.width, p.height - 7);
                    ctx.fillStyle = "#f39c12"; // Spring coil effect
                    ctx.fillRect(p.x + 10, p.y, p.width - 20, 7);
                }

                // Floor number identifier mini-text
                ctx.fillStyle = "rgba(255,255,255,0.3)";
                ctx.font = "10px Arial";
                ctx.fillText("B" + p.floor, p.x + 5, p.y + 12);
            });

            // Draw Player
            ctx.fillStyle = "#2ecc71"; // Vibrant Green Kid character
            ctx.fillRect(player.x, player.y, player.width, player.height);
            
            // Eye direction indicator
            ctx.fillStyle = "#000";
            if (keys.right) {
                ctx.fillRect(player.x + 12, player.y + 4, 4, 4);
            } else if (keys.left) {
                ctx.fillRect(player.x + 4, player.y + 4, 4, 4);
            } else {
                ctx.fillRect(player.x + 5, player.y + 4, 4, 4);
                ctx.fillRect(player.x + 11, player.y + 4, 4, 4);
            }
        }

        function endGame() {
            isGameOver = true;
            clearInterval(gameInterval);
            finalScoreText.innerText = "You reached Floor B" + highestFloorReached;
            gameOverScreen.style.display = "flex";
        }

        // Start the game for the first time
        resetGame();
    </script>
</body>
</html>
