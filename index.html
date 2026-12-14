<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Расписание 7А</title>
<style>
  body {
    margin: 0;
    font-family: 'Segoe UI', system-ui, sans-serif;
    background: linear-gradient(135deg, #ffe6f0 0%, #ffffff 100%);
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    color: #5a4a5a;
  }
  .card {
    background: rgba(255,255,255,0.95);
    backdrop-filter: blur(10px);
    border-radius: 28px;
    padding: 26px 28px;
    box-shadow: 0 10px 30px rgba(214, 106, 158, 0.25);
    text-align: center;
    max-width: 350px;
    width: 90%;
    border: 2px solid #ffd6e7;
  }
  h1 {
    font-size: 18px;
    margin: 0 0 4px;
    color: #b56a8a;
    font-weight: 600;
  }
  .day {
    font-size: 14px;
    color: #c99ab5;
    margin-bottom: 8px;
  }
  .time {
    font-size: 40px;
    font-weight: 700;
    color: #e05a9a;
    letter-spacing: 1px;
    margin: 4px 0;
  }
  .status {
    font-size: 14px;
    margin: 8px 0 2px;
    color: #b58aa5;
  }
  .subject {
    font-size: 23px;
    font-weight: 700;
    color: #d46a9e;
    margin: 4px 0;
    min-height: 28px;
  }
  .lesson-num {
    font-size: 15px;
    color: #b58aa5;
  }
  .room {
    margin-top: 12px;
    font-size: 15px;
    background: #fff0f6;
    border-radius: 16px;
    padding: 10px;
    color: #c06090;
  }
  .room strong {
    font-size: 22px;
    display: block;
    margin-top: 2px;
    color: #e05a9a;
  }
  .countdown {
    margin-top: 12px;
    font-size: 16px;
    color: #b58aa5;
  }
  .countdown strong {
    color: #e05a9a;
    font-size: 24px;
    display: block;
    margin-top: 2px;
  }
</style>
</head>
<body>
  <div class="card">
    <h1>🎀 Расписание 7А</h1>
    <div class="day" id="day">—</div>
    <div class="time" id="clock">--:--:--</div>
    <div class="status" id="status">Загрузка...</div>
    <div class="subject" id="subject">—</div>
    <div class="lesson-num" id="lessonNum"></div>
    <div class="room">Кабинет <strong id="room">—</strong></div>
    <div class="countdown" id="countdown"></div>
  </div>

<script>
const rooms = {
  "РОВ": "10",
  "Алгебра": "10",
  "Геометрия": "10",
  "Русский язык": "16",
  "Литература": "16",
  "Английский язык": "20/23",
  "История": "12",
  "География": "15",
  "Биология": "6",
  "Химия": "13",
  "Физика": "20",
  "Информатика": "1А/21",
  "Музыка": "8",
  "Изо": "13",
  "Труд": "—",
  "Физра": "—",
  "РМГ": "10"
};

const schedule = {
  1: ["РОВ", "Алгебра", "Физра", "История", "Физика", "Английский язык", "Русский язык"],
  2: ["Химия", "Английский язык", "Геометрия", "Русский язык", "География", "Литература"],
  3: ["Физра", "Физика", "Алгебра", "История", "Биология", "Информатика", "Русский язык"],
  4: ["Труд", "Труд", "Русский язык", "Геометрия", "Английский язык", "Музыка", "РМГ"],
  5: ["Русский язык", "Алгебра", "Вс", "Изо", "История", "Литература", "География"]
};

const daysNames = ["Воскресенье","Понедельник","Вторник","Среда","Четверг","Пятница","Суббота"];

const times = [
  { start: "13:30", end: "14:10" },
  { start: "14:20", end: "15:00" },
  { start: "15:10", end: "15:50" },
  { start: "16:00", end: "16:40" },
  { start: "16:50", end: "17:30" },
  { start: "17:35", end: "18:15" },
  { start: "18:20", end: "19:00" }
];

function toMin(t) {
  const [h, m] = t.split(":").map(Number);
  return h * 60 + m;
}

function fmt(min) {
  const m = Math.floor(min);
  const s = Math.floor((min - m) * 60);
  return `${String(m).padStart(2,"0")} мин ${String(s).padStart(2,"0")} сек`;
}

function update() {
  const now = new Date();
  const h = now.getHours(), m = now.getMinutes(), s = now.getSeconds();
  const nowMin = h * 60 + m + s / 60;
  const dayOfWeek = now.getDay();

  document.getElementById("clock").textContent =
    [h, m, s].map(x => String(x).padStart(2,"0")).join(":");
  document.getElementById("day").textContent = daysNames[dayOfWeek] || "";

  const statusEl = document.getElementById("status");
  const subjectEl = document.getElementById("subject");
  const lessonNumEl = document.getElementById("lessonNum");
  const cdEl = document.getElementById("countdown");
  const roomEl = document.getElementById("room");

  const todaySubjects = schedule[dayOfWeek];

  if (!todaySubjects) {
    statusEl.textContent = "Сегодня выходной 🎉";
    subjectEl.textContent = "Отдыхай!";
    lessonNumEl.textContent = "";
    roomEl.textContent = "—";
    cdEl.innerHTML = "";
    return;
  }

  let currentIndex = -1;
  for (let i = 0; i < times.length; i++) {
    if (nowMin >= toMin(times[i].start) && nowMin < toMin(times[i].end)) {
      currentIndex = i;
      break;
    }
  }

  if (currentIndex !== -1) {
    const subj = todaySubjects[currentIndex] || "—";
    statusEl.textContent = "Сейчас идёт урок";
    subjectEl.textContent = subj;
    lessonNumEl.textContent = `${currentIndex + 1} урок`;
    roomEl.textContent = rooms[subj] || "—";
    const left = toMin(times[currentIndex].end) - nowMin;
    cdEl.innerHTML = `До конца: <strong>${fmt(left)}</strong>`;
    return;
  }

  let nextIndex = -1;
  for (let i = 0; i < times.length; i++) {
    if (nowMin < toMin(times[i].start)) {
      nextIndex = i;
      break;
    }
  }

  if (nextIndex !== -1) {
    const subj = todaySubjects[nextIndex] || "—";
    if (nextIndex === 0) {
      statusEl.textContent = "Скоро начало уроков";
    } else {
      statusEl.textContent = "Сейчас перемена";
    }
    subjectEl.textContent = subj;
    lessonNumEl.textContent = `Следующий: ${nextIndex + 1} урок`;
    roomEl.textContent = rooms[subj] || "—";
    const left = toMin(times[nextIndex].start) - nowMin;
    cdEl.innerHTML = `До начала: <strong>${fmt(left)}</strong>`;
  } else {
    statusEl.textContent = "Уроки на сегодня закончились 🎉";
    subjectEl.textContent = "Отдыхай!";
    lessonNumEl.textContent = "";
    roomEl.textContent = "—";
    cdEl.innerHTML = "";
  }
}

update();
setInterval(update, 1000);
</script>
</body>
</html>
