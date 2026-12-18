<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="theme-color" content="#28a745">
    <title>Без сигарет</title>
    <!-- Иконка приложения (встроенная в код) -->
    <link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://w3.org viewBox=%220 0 100 100%22><rect width=%22100%22 height=%22100%22 rx=%2220%22 fill=%22%2328a745%22/><text x=%2250%22 y=%2268%22 font-size=%2255%22 text-anchor=%22middle%22 fill=%22white%22>🚭</text></svg>">
    <link rel="apple-touch-icon" href="data:image/svg+xml,<svg xmlns=%22http://w3.org viewBox=%220 0 100 100%22><rect width=%22100%22 height=%22100%22 fill=%22%2328a745%22/><text x=%2250%22 y=%2268%22 font-size=%2255%22 text-anchor=%22middle%22 fill=%22white%22>🚭</text></svg>">
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background: #f0f2f5;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            padding: 15px;
            box-sizing: border-box;
        }
        .card {
            background: #ffffff;
            padding: 30px 25px;
            border-radius: 20px;
            box-shadow: 0 8px 24px rgba(0,0,0,0.08);
            width: 100%;
            max-width: 360px;
            text-align: center;
        }
        h2 { margin-top: 0; color: #1c1e21; font-size: 20px; }
        .timer {
            font-size: 56px;
            font-weight: bold;
            color: #1c1e21;
            margin: 20px 0;
            font-variant-numeric: tabular-nums;
        }
        .status {
            font-size: 16px;
            color: #606770;
            margin-bottom: 20px;
        }
        .status b { color: #1877f2; }
        button {
            width: 100%;
            padding: 15px;
            font-size: 16px;
            font-weight: 600;
            border: none;
            border-radius: 12px;
            cursor: pointer;
            transition: 0.2s;
        }
        .btn-main {
            background: #28a745;
            color: white;
        }
        .btn-main:hover:not(:disabled) { background: #218838; }
        .btn-main:disabled {
            background: #e4e6eb;
            color: #bcc0c4;
            cursor: not-allowed;
        }
        .settings {
            margin-top: 25px;
            padding-top: 20px;
            border-top: 1px solid #ebedf0;
            text-align: left;
            font-size: 14px;
            color: #4b4f56;
        }
        .setting-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 12px;
        }
        input {
            width: 70px;
            padding: 8px;
            border: 1px solid #ccd0d5;
            border-radius: 8px;
            text-align: center;
            font-size: 15px;
        }
        .btn-reset {
            background: transparent;
            color: #dc3545;
            font-size: 13px;
            padding: 8px;
            margin-top: 10px;
        }
        .btn-reset:hover { background: #fff5f5; }
    </style>
</head>
<body>

<div class="card">
    <h2 id="title">Сейчас можно покурить</h2>
    <div class="timer" id="timer">00:00</div>
    <div class="status">Следующий перерыв: <b id="interval-display">60</b> мин.</div>

    <button class="btn-main" id="start-btn" onclick="startTimer()">Я покурил — запустить таймер</button>

    <div class="settings">
        <div class="setting-row">
            <label for="step-input">Увеличивать на (мин):</label>
            <input type="number" id="step-input" value="2" min="1" max="60" onchange="saveSettings()">
        </div>
        <div class="setting-row">
            <label for="init-input">Начальный интервал (мин):</label>
            <input type="number" id="init-input" value="60" min="1" max="1440">
        </div>
        <button class="btn-reset" onclick="resetProgress()">Сбросить прогресс до начального</button>
    </div>
</div>

<script>
    let currentInterval = Number(localStorage.getItem('smoke_interval')) || 60;
    let step = Number(localStorage.getItem('smoke_step')) || 2;
    let countdown = null;

    document.getElementById('step-input').value = step;
    document.getElementById('init-input').value = currentInterval;
    updateDisplay();

    function updateDisplay() {
        document.getElementById('interval-display').innerText = currentInterval;
    }

    function saveSettings() {
        step = Number(document.getElementById('step-input').value) || 2;
        localStorage.setItem('smoke_step', step);
    }

    function playSignal() {
        try {
            const ctx = new (window.AudioContext || window.webkitAudioContext)();
            const osc = ctx.createOscillator();
            const gain = ctx.createGain();
            osc.connect(gain);
            gain.connect(ctx.destination);
            osc.type = 'sine';
            osc.frequency.value = 880;
            osc.start();
            gain.gain.exponentialRampToValueAtTime(0.00001, ctx.currentTime + 1.2);
            setTimeout(() => osc.stop(), 1200);
        } catch (e) {}
    }

    function startTimer() {
        const btn = document.getElementById('start-btn');
        const title = document.getElementById('title');
        btn.disabled = true;
        title.innerText = "Ждем следующего перекура...";

        const endTime = Date.now() + currentInterval * 60 * 1000;

        countdown = setInterval(() => {
            const remainingMs = endTime - Date.now();

            if (remainingMs <= 0) {
                clearInterval(countdown);
                document.getElementById('timer').innerText = "00:00";
                title.innerText = "Время вышло! Можно покурить";
                btn.disabled = false;

                currentInterval += step;
                localStorage.setItem('smoke_interval', currentInterval);
                updateDisplay();

                playSignal();
                alert("Дзинь! Время вышло, можно покурить.");
                return;
            }

            const totalSeconds = Math.ceil(remainingMs / 1000);
            const mins = Math.floor(totalSeconds / 60);
            const secs = totalSeconds % 60;
            document.getElementById('timer').innerText =
                `${String(mins).padStart(2, '0')}:${String(secs).padStart(2, '0')}`;
        }, 250);
    }

    function resetProgress() {
        if (confirm("Сбросить текущий прогресс к начальному интервалу?")) {
            clearInterval(countdown);
            currentInterval = Number(document.getElementById('init-input').value) || 60;
            localStorage.setItem('smoke_interval', currentInterval);
            updateDisplay();
            document.getElementById('timer').innerText = "00:00";
            document.getElementById('title').innerText = "Сейчас можно покурить";
            document.getElementById('start-btn').disabled = false;
        }
    }
</script>

</body>
</html>
