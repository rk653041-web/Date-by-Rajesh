# Date-by-Rajesh
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>A Question Worth Asking</title>
    <style>
        :root {
            --bg-gradient: linear-gradient(135deg, #2b3148 0%, #683b4b 50%, #c47671 100%);
            --card-bg: rgba(255, 255, 255, 0.08);
            --card-border: rgba(255, 255, 255, 0.15);
            --text-color: #ffffff;
            --text-secondary: #e0b3b3;
            --accent-color: #f7a3a3;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background: var(--bg-gradient);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            color: var(--text-color);
            overflow-x: hidden;
            padding: 20px;
        }

        .container {
            width: 100%;
            max-width: 420px;
            min-height: 550px;
            background: var(--card-bg);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border: 1px solid var(--card-border);
            border-radius: 24px;
            padding: 35px 25px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
            position: relative;
        }

        .step {
            display: none;
            width: 100%;
            animation: fadeIn 0.5s ease forwards;
        }

        .step.active {
            display: flex;
            flex-direction: column;
            align-items: center;
            height: 100%;
            width: 100%;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .icon-heart {
            color: var(--accent-color);
            font-size: 24px;
            margin-bottom: 20px;
        }

        h2 {
            font-size: 1.8rem;
            font-weight: 400;
            margin-bottom: 8px;
            letter-spacing: -0.5px;
        }

        .subtitle {
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            color: var(--text-secondary);
            margin-bottom: 40px;
        }

        /* Buttons & Inputs */
        .btn-group {
            display: flex;
            gap: 15px;
            width: 100%;
            justify-content: center;
            position: relative;
        }

        button {
            padding: 12px 35px;
            border-radius: 50px;
            border: 1px solid var(--card-border);
            background: rgba(255, 255, 255, 0.1);
            color: white;
            font-size: 1rem;
            cursor: pointer;
            transition: all 0.2s;
            outline: none;
        }

        button:hover {
            background: white;
            color: #4a283c;
        }

        /* Step 2: Custom Simple Calendar Layout */
        .calendar-grid {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            gap: 8px;
            width: 100%;
            margin-bottom: 30px;
        }
        .cal-header {
            font-weight: 600;
            color: var(--text-secondary);
            font-size: 0.8rem;
            padding-bottom: 5px;
        }
        .cal-day {
            padding: 10px 0;
            border-radius: 50%;
            cursor: pointer;
            font-size: 0.9rem;
            transition: 0.2s;
        }
        .cal-day:hover:not(.empty):not(.disabled) {
            background: rgba(255,255,255,0.2);
        }
        .cal-day.disabled {
            opacity: 0.3;
            cursor: not-allowed;
            pointer-events: none;
        }
        .cal-day.selected {
            background: var(--accent-color) !important;
            color: #2b3148 !important;
            font-weight: bold;
        }
        .cal-day.empty { cursor: default; }

        /* Step 3: Time Selection Options */
        .options-list {
            display: flex;
            flex-direction: column;
            gap: 12px;
            width: 100%;
            margin-bottom: 20px;
        }
        .option-item {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid var(--card-border);
            padding: 15px 20px;
            border-radius: 15px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            cursor: pointer;
            transition: 0.2s;
        }
        .option-item:hover {
            background: rgba(255, 255, 255, 0.15);
        }
        .option-item.selected {
            border-color: var(--accent-color);
            background: rgba(247, 163, 163, 0.15);
        }
        .option-time {
            color: var(--text-secondary);
            font-size: 0.9rem;
        }

        /* Step 4: Food Grid Selection */
        .food-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 12px;
            width: 100%;
            margin-bottom: 20px;
        }
        .food-item {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid var(--card-border);
            padding: 15px 10px;
            border-radius: 15px;
            cursor: pointer;
            display: flex;
            flex-direction: column;
            gap: 8px;
            font-size: 0.85rem;
            transition: 0.2s;
        }
        .food-item:hover { background: rgba(255, 255, 255, 0.12); }
        .food-item.selected {
            border-color: var(--accent-color);
            background: rgba(247, 163, 163, 0.15);
        }
        .food-emoji { font-size: 1.5rem; }
        .selection-summary {
            font-size: 0.85rem;
            color: var(--accent-color);
            margin-bottom: 15px;
            font-style: italic;
            min-height: 20px;
        }

        /* Step 5: Final Screen Layout */
        .summary-block {
            width: 100%;
            text-align: left;
            background: rgba(255, 255, 255, 0.03);
            border-radius: 16px;
            padding: 20px;
            margin-bottom: 25px;
            border: 1px solid rgba(255, 255, 255, 0.05);
        }
        .summary-label {
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            color: var(--text-secondary);
            margin-bottom: 4px;
        }
        .summary-value {
            font-size: 1.1rem;
            margin-bottom: 18px;
            font-weight: 300;
        }
        .summary-value:last-child { margin-bottom: 0; }
        .final-quote {
            font-size: 0.95rem;
            line-height: 1.5;
            color: var(--accent-color);
            margin-bottom: 30px;
            font-weight: 300;
        }
        .btn-calendar {
            background: white;
            color: #4a283c;
            font-weight: 600;
            width: 100%;
            letter-spacing: 1px;
            font-size: 0.85rem;
        }
        
        /* Embedded Hidden Audio Elements for Clips */
        iframe {
            display: none;
            width: 0;
            height: 0;
            border: 0;
        }
    </style>
</head>
<body>

<div id="audio-container"></div>

<div class="container">
    <div id="step-1" class="step active">
        <div class="icon-heart">♥</div>
        <h2>Will you go on a date with me?</h2>
        <div class="subtitle">A question worth asking</div>
        <div class="btn-group">
            <button id="btn-yes" onclick="nextStep(2)">Yes</button>
            <button id="btn-no" onmouseover="evadeButton(this)" onclick="handleNoClick(this)" style="position: absolute; left: 55%;">No</button>
        </div>
    </div>

    <div id="step-2" class="step">
        <div class="icon-heart">📅</div>
        <h2>When are you free?</h2>
        <div class="subtitle">Pick a date</div>
        
        <div style="margin-bottom: 15px; font-size: 0.9rem; letter-spacing: 1px;">JUNE 2026</div>
        <div class="calendar-grid">
            <div class="cal-header">Su</div><div class="cal-header">Mo</div><div class="cal-header">Tu</div><div class="cal-header">We</div><div class="cal-header">Th</div><div class="cal-header">Fr</div><div class="cal-header">Sa</div>
            
            <div class="cal-day empty"></div>
            <div class="cal-day disabled">1</div><div class="cal-day disabled">2</div><div class="cal-day disabled">3</div><div class="cal-day disabled">4</div><div class="cal-day disabled">5</div><div class="cal-day disabled">6</div>
            <div class="cal-day disabled">7</div><div class="cal-day disabled">8</div><div class="cal-day disabled">9</div><div class="cal-day disabled">10</div><div class="cal-day disabled">11</div><div class="cal-day disabled">12</div><div class="cal-day disabled">13</div>
            <div class="cal-day disabled">14</div><div class="cal-day disabled">15</div><div class="cal-day disabled">16</div><div class="cal-day disabled">17</div><div class="cal-day disabled">18</div><div class="cal-day disabled">19</div><div class="cal-day disabled">20</div>
            <div class="cal-day disabled">21</div><div class="cal-day disabled">22</div><div class="cal-day disabled">23</div>
            
            <div class="cal-day" onclick="selectDate(this, 'Wednesday, June 24')">24</div><div class="cal-day" onclick="selectDate(this, 'Thursday, June 25')">25</div><div class="cal-day" onclick="selectDate(this, 'Friday, June 26')">26</div><div class="cal-day" onclick="selectDate(this, 'Saturday, June 27')">27</div>
            <div class="cal-day" onclick="selectDate(this, 'Sunday, June 28')">28</div><div class="cal-day" onclick="selectDate(this, 'Monday, June 29')">29</div><div class="cal-day" onclick="selectDate(this, 'Tuesday, June 30')">30</div>
        </div>
        <button onclick="goToTimeStep()" id="date-next" style="opacity: 0.5; pointer-events: none;">Next</button>
    </div>

    <div id="step-3" class="step">
        <div class="icon-heart">🕒</div>
        <h2>What time?</h2>
        <div class="subtitle">Choose your hour</div>
        <div class="options-list">
            <div class="option-item" onclick="selectTime(this, '7:00 PM')">
                <span>Evening</span><span class="option-time">7:00 PM</span>
            </div>
            <div class="option-item" onclick="selectTime(this, '8:30 PM')">
                <span>Night</span><span class="option-time">8:30 PM</span>
            </div>
            <div class="option-item" onclick="selectTime(this, '10:00 PM')">
                <span>Late Night</span><span class="option-time">10:00 PM</span>
            </div>
        </div>
        <button onclick="goToFoodStep()" id="time-next" style="opacity: 0.5; pointer-events: none;">Next</button>
    </div>

    <div id="step-4" class="step">
        <div class="icon-heart">🍕</div>
        <h2>What are we feeling?</h2>
        <div class="subtitle">Pick one or more</div>
        <div class="food-grid">
            <div class="food-item" onclick="toggleFood(this, 'Sushi')"><div class="food-emoji">🍣</div><div>Sushi</div></div>
            <div class="food-item" onclick="toggleFood(this, 'Pasta')"><div class="food-emoji">🍝</div><div>Pasta</div></div>
            <div class="food-item" onclick="toggleFood(this, 'Pizza')"><div class="food-emoji">🍕</div><div>Pizza</div></div>
            <div class="food-item" onclick="toggleFood(this, 'Biryani')"><div class="food-emoji">🍲</div><div>Biryani</div></div>
            <div class="food-item" onclick="toggleFood(this, 'Kebabs')"><div class="food-emoji">🍢</div><div>Kebabs</div></div>
            <div class="food-item" onclick="toggleFood(this, 'Butter Chicken')"><div class="food-emoji">🍗</div><div>Butter Chicken</div></div>
            <div class="food-item" onclick="toggleFood(this, 'Ramen')"><div class="food-emoji">🍜</div><div>Ramen</div></div>
            <div class="food-item" onclick="toggleFood(this, 'Burgers')"><div class="food-emoji">🍔</div><div>Burgers</div></div>
            <div class="food-item" onclick="toggleFood(this, 'Desserts')"><div class="food-emoji">🍰</div><div>Desserts</div></div>
        </div>
        <div class="selection-summary" id="food-summary"></div>
        <button onclick="compileFinalScreen()" id="food-next" style="opacity: 0.5; pointer-events: none;">Let's go ✦</button>
    </div>

    <div id="step-5" class="step">
        <div class="icon-heart">✦</div>
        <h2>It's a date.</h2>
        <div class="subtitle">Something wonderful awaits</div>
        
        <div class="summary-block">
            <div class="summary-label">When</div>
            <div class="summary-value" id="final-date">Saturday, June 20 @ 7:00 PM</div>
            
            <div class="summary-label">What we're having</div>
            <div class="summary-value" id="final-food">Biryani & Kebabs & Desserts</div>
        </div>

        <div class="final-quote">✦ Every great love story has a first evening. This is ours.</div>
        <button class="btn-calendar" onclick="alert('Added to your calendar! See you then.')">ADD TO CALENDAR</button>
    </div>
</div>

<script>
    let selectedDateVal = "";
    let selectedTimeVal = "";
    let selectedFoods = [];
    let audioTimer;

    function nextStep(stepNum) {
        document.querySelectorAll('.step').forEach(s => s.classList.remove('active'));
        document.getElementById(`step-${stepNum}`).classList.add('active');
    }

    function evadeButton(btn) {
        const container = document.querySelector('.container');
        const containerRect = container.getBoundingClientRect();
        const btnRect = btn.getBoundingClientRect();

        const maxX = containerRect.width - btnRect.width - 40;
        const maxY = containerRect.height - btnRect.height - 40;

        const randomX = Math.floor(Math.random() * maxX) + 20;
        const randomY = Math.floor(Math.random() * maxY) + 20;

        btn.style.position = 'absolute';
        btn.style.left = randomX + 'px';
        btn.style.top = randomY + 'px';
    }

    // Handles playing specific timestamp clips from YouTube using standard URL query rules
    function playAudioClip(videoId, startSec, durationMs) {
        clearTimeout(audioTimer);
        const container = document.getElementById('audio-container');
        
        // Injecting YouTube background embed with autoplay and explicit start markers
        container.innerHTML = `<iframe src="https://www.youtube.com/embed/${videoId}?autoplay=1&start=${startSec}&enablejsapi=1" allow="autoplay"></iframe>`;
        
        // Destroys player once designated cut runtime concludes
        audioTimer = setTimeout(() => {
            container.innerHTML = "";
        }, durationMs);
    }

    function handleNoClick(btn) {
        evadeButton(btn);
        // Play "Mujhsa Na" from 0:28 to 0:36 (8 seconds duration)
        playAudioClip('u2eO4OeMRZk', 28, 8000);
    }

    function selectDate(element, dateStr) {
        document.querySelectorAll('.cal-day').forEach(d => d.classList.remove('selected'));
        element.classList.add('selected');
        selectedDateVal = dateStr;
        
        const nextBtn = document.getElementById('date-next');
        nextBtn.style.opacity = "1";
        nextBtn.style.pointerEvents = "auto";
    }

    function goToTimeStep() { nextStep(3); }

    function selectTime(element, timeStr) {
        document.querySelectorAll('.option-item').forEach(i => i.classList.remove('selected'));
        element.classList.add('selected');
        selectedTimeVal = timeStr;

        const nextBtn = document.getElementById('time-next');
        nextBtn.style.opacity = "1";
        nextBtn.style.pointerEvents = "auto";
    }

    function goToFoodStep() { nextStep(4); }

    function toggleFood(element, foodName) {
        element.classList.toggle('selected');
        if (element.classList.contains('selected')) {
            selectedFoods.push(foodName);
        } else {
            selectedFoods = selectedFoods.filter(item => item !== foodName);
        }

        const summaryText = document.getElementById('food-summary');
        const nextBtn = document.getElementById('food-next');

        if (selectedFoods.length > 0) {
            summaryText.innerText = selectedFoods.join(' + ') + " — bold choice!";
            nextBtn.style.opacity = "1";
            nextBtn.style.pointerEvents = "auto";
        } else {
            summaryText.innerText = "";
            nextBtn.style.opacity = "0.5";
            nextBtn.style.pointerEvents = "none";
        }
    }

    function compileFinalScreen() {
        document.getElementById('final-date').innerText = `${selectedDateVal} \n @ ${selectedTimeVal}`;
        document.getElementById('final-food').innerText = selectedFoods.join(' & ');
        
        // Play "TU MERA" from 1:15 to 1:25 (10 seconds duration)
        playAudioClip('8egyJecRnho', 75, 10000);
        
        nextStep(5);
    }
</script>

</body>
</html>
