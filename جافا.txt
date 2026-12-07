
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

const SIZE = 20;
const TOTAL = 30;

let snake = [];
let food = {};
let obstacles = [];
let direction = "right";
let nextDirection = "right";

let score = 0;
let level = 1;
let best = Number(localStorage.getItem("snakeBest")) || 0;

let speed = 130;
let timer = null;
let running = false;
let paused = false;

document.getElementById("best").textContent = best;

function randomPosition() {
    return {
        x: Math.floor(Math.random() * TOTAL),
        y: Math.floor(Math.random() * TOTAL)
    };
}

function occupied(x, y) {
    return snake.some(p => p.x === x && p.y === y) ||
        obstacles.some(p => p.x === x && p.y === y);
}

function createFood() {
    let p;

    do {
        p = randomPosition();
    } while (occupied(p.x, p.y));

    return p;
}

function createObstacles() {
    obstacles = [];

    let count = 4 + level * 2;

    for (let i = 0; i < count; i++) {
        let p = randomPosition();

        if (
            !occupied(p.x, p.y) &&
            !(p.x < 5 && p.y < 5) &&
            !(food.x === p.x && food.y === p.y)
        ) {
            obstacles.push(p);
        }
    }
}

function startGame() {
    clearInterval(timer);

    snake = [
        {x: 10, y: 15},
        {x: 9, y: 15},
        {x: 8, y: 15}
    ];

    direction = "right";
    nextDirection = "right";

    score = 0;
    level = 1;
    speed = 130;

    obstacles = [];
    food = createFood();

    createObstacles();

    running = true;
    paused = false;

    updateStats();

    document.getElementById("overlay").style.display = "none";

    runLoop();
    draw();
}

function runLoop() {
    clearInterval(timer);
    timer = setInterval(update, speed);
}

function changeDirection(dir) {
    const opposite = {
        up: "down",
        down: "up",
        left: "right",
        right: "left"
    };

    if (dir !== opposite[direction]) {
        nextDirection = dir;
    }
}

document.addEventListener("keydown", function(e) {
    const keys = {
        ArrowUp: "up",
        ArrowDown: "down",
        ArrowLeft: "left",
        ArrowRight: "right",
        w: "up",
        s: "down",
        a: "left",
        d: "right"
    };

    if (keys[e.key]) {
        e.preventDefault();
        changeDirection(keys[e.key]);
    }

    if (e.code === "Space" && running) {
        e.preventDefault();
        pauseGame();
    }
});

document.querySelectorAll("[data-dir]").forEach(button => {
    button.addEventListener("click", function() {
        changeDirection(this.dataset.dir);
    });
});

function update() {
    direction = nextDirection;

    let head = {...snake[0]};

    if (direction === "up") head.y--;
    if (direction === "down") head.y++;
    if (direction === "left") head.x--;
    if (direction === "right") head.x++;

    const eating = head.x === food.x && head.y === food.y;

    // Check collision correctly
    // When eating, the tail does not move.
    const bodyToCheck = eating ? snake : snake.slice(0, -1);

    if (
        head.x < 0 ||
        head.x >= TOTAL ||
        head.y < 0 ||
        head.y >= TOTAL ||
        obstacles.some(p => p.x === head.x && p.y === head.y) ||
        bodyToCheck.some(p => p.x === head.x && p.y === head.y)
    ) {
        gameOver();
        return;
    }

    snake.unshift(head);

    if (eating) {
        score += 10;

        // Create new food after eating
        food = createFood();

        if (score % 50 === 0) {
            level++;
            speed = Math.max(50, speed - 10);

            createObstacles();
            runLoop();
        }

        updateStats();

    } else {
        snake.pop();
    }

    draw();
}

function draw() {
    ctx.fillStyle = "#080816";
    ctx.fillRect(0, 0, 600, 600);

    // Grid
    ctx.strokeStyle = "#17172d";
    ctx.lineWidth = 1;

    for (let i = 0; i <= 600; i += SIZE) {
        ctx.beginPath();
        ctx.moveTo(i, 0);
        ctx.lineTo(i, 600);
        ctx.stroke();

        ctx.beginPath();
        ctx.moveTo(0, i);
        ctx.lineTo(600, i);
        ctx.stroke();
    }

    // Obstacles
    obstacles.forEach(p => {
        ctx.fillStyle = "#a855f7";
        ctx.shadowColor = "#a855f7";
        ctx.shadowBlur = 15;

        ctx.fillRect(
            p.x * SIZE + 3,
            p.y * SIZE + 3,
            14,
            14
        );
    });

    // Food
    ctx.fillStyle = "#ff3864";
    ctx.shadowColor = "#ff3864";
    ctx.shadowBlur = 20;

    ctx.beginPath();
    ctx.arc(
        food.x * SIZE + 10,
        food.y * SIZE + 10,
        7,
        0,
        Math.PI * 2
    );
    ctx.fill();

    // Snake
    snake.forEach((p, i) => {
        ctx.fillStyle = i === 0 ? "#ffffff" : "#00fff0";
        ctx.shadowColor = "#00fff0";
        ctx.shadowBlur = 15;

        ctx.fillRect(
            p.x * SIZE + 2,
            p.y * SIZE + 2,
            16,
            16
        );
    });

    ctx.shadowBlur = 0;
}

function updateStats() {
    document.getElementById("score").textContent = score;
    document.getElementById("level").textContent = level;

    if (score > best) {
        best = score;
        localStorage.setItem("snakeBest", best);
    }

    document.getElementById("best").textContent = best;
}

function pauseGame() {
    if (!running) return;

    paused = !paused;

    if (paused) {
        clearInterval(timer);

        document.getElementById("message").textContent = "PAUSED";
        document.getElementById("description").textContent = "GAME PAUSED";
        document.getElementById("startBtn").textContent = "RESUME";
        document.getElementById("overlay").style.display = "flex";

    } else {
        document.getElementById("overlay").style.display = "none";
        runLoop();
    }
}

function gameOver() {
    clearInterval(timer);
    running = false;
    paused = false;

    updateStats();

    document.getElementById("message").textContent = "GAME OVER";
    document.getElementById("description").textContent =
        "YOUR SCORE: " + score;

    document.getElementById("startBtn").textContent = "PLAY AGAIN";
    document.getElementById("overlay").style.display = "flex";
}

// Buttons
document.getElementById("startBtn").onclick = function() {
    if (paused) {
        pauseGame();
    } else {
        startGame();
    }
};

document.getElementById("pauseBtn").onclick = pauseGame;
document.getElementById("restartBtn").onclick = startGame;

// Initial screen
snake = [
    {x: 10, y: 15},
    {x: 9, y: 15},
    {x: 8, y: 15}
];

food = {x: 20, y: 15};
obstacles = [];

draw();
