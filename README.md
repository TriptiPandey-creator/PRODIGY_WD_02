# PRODIGY_WD_02
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Stopwatch App</title>
  <style>
    body {
      margin: 0;
      padding: 0;
      font-family: Arial, sans-serif;
      background: #f0f4f8;
      display: flex;
      flex-direction: column;
      align-items: center; /* Centers everything horizontally */
      min-height: 100vh;
    }

    h1.page-title {
      margin-top: 20px;
      margin-bottom: 40px;
      color: #333;
      text-align: center; /* Centers text */
    }

    .stopwatch {
      background: #fff;
      padding: 40px;
      border-radius: 15px;
      box-shadow: 0 5px 20px rgba(0,0,0,0.2);
      text-align: center;
    }

    #time {
      font-size: 60px;
      margin-bottom: 30px;
      font-weight: bold;
      color: #333;
    }

    button {
      padding: 12px 25px;
      margin: 5px;
      font-size: 16px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      background-color: #4CAF50;
      color: white;
      transition: background 0.3s;
    }

    button:hover {
      background-color: #45a049;
    }

    #pause { background-color: #f39c12; }
    #pause:hover { background-color: #e67e22; }

    #reset { background-color: #e74c3c; }
    #reset:hover { background-color: #c0392b; }

    #lap { background-color: #3498db; }
    #lap:hover { background-color: #2980b9; }

    ul {
      list-style-type: none;
      padding: 0;
      margin-top: 20px;
      text-align: left;
      max-height: 150px;
      overflow-y: auto;
    }

    li {
      padding: 5px 10px;
      background: #f1f1f1;
      margin-bottom: 5px;
      border-radius: 5px;
      font-family: monospace;
    }
  </style>
</head>
<body>

  <!-- Centered Page Heading -->
  <h1 class="page-title">⏱ Stopwatch App</h1>

  <!-- Stopwatch container -->
  <div class="stopwatch">
    <h1 id="time">00:00:00</h1>
    <button id="start">Start</button>
    <button id="pause">Pause</button>
    <button id="reset">Reset</button>
    <button id="lap">Lap</button>

    <ul id="laps"></ul>
  </div>

  <script>
    let hours = 0, minutes = 0, seconds = 0;
    let timer;
    let running = false;

    const timeDisplay = document.getElementById('time');
    const lapsList = document.getElementById('laps');

    function updateTime() {
      seconds++;
      if (seconds === 60) { seconds = 0; minutes++; }
      if (minutes === 60) { minutes = 0; hours++; }

      const format = (num) => num.toString().padStart(2, '0');
      timeDisplay.textContent = `${format(hours)}:${format(minutes)}:${format(seconds)}`;
    }

    document.getElementById('start').addEventListener('click', () => {
      if (!running) {
        timer = setInterval(updateTime, 1000);
        running = true;
      }
    });

    document.getElementById('pause').addEventListener('click', () => {
      clearInterval(timer);
      running = false;
    });

    document.getElementById('reset').addEventListener('click', () => {
      clearInterval(timer);
      running = false;
      hours = minutes = seconds = 0;
      timeDisplay.textContent = "00:00:00";
      lapsList.innerHTML = '';
    });

    document.getElementById('lap').addEventListener('click', () => {
      const li = document.createElement('li');
      li.textContent = timeDisplay.textContent;
      lapsList.appendChild(li);
    });
  </script>

</body>
</html>
