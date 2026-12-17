import csv
import io
import os
import sqlite3
from datetime import datetime
from functools import wraps
from flask import (
    Flask,
    Response,
    jsonify,
    render_template_string,
    request,
    redirect,
    url_for,
    session,
)

app = Flask(__name__)
DB_PATH = "quiz_results.db"

app.secret_key = os.environ.get("FLASK_SECRET_KEY", "change-this-to-a-long-random-secret-key")
ADMIN_PASSWORD = os.environ.get("QUIZ_ADMIN_PASSWORD", "my-secret-admin-pass")
MAX_VIOLATIONS = 2
TEACHER_PASS = "TEACHER2026"
OVERRIDE_CODE = "1123456"

QUESTIONS = [
    {
        "id": "q1",
        "question": "Який символ використовується для коментаря в одному рядку в Python?",
        "options": ["//", "#", "/*", "--"],
        "answer": "#",
    },
    {
        "id": "q2",
        "question": "Що таке SQLite у контексті вебпроєкту?",
        "options": [
            "Мова стилів для кнопок",
            "Легка база даних у вигляді файлу",
            "Протокол передачі пошти",
            "Тип відеокарти",
        ],
        "answer": "Легка база даних у вигляді файлу",
    },
    {
        "id": "q3",
        "question": "Який HTTP-метод зазвичай використовують для відправки форм на сервер?",
        "options": ["GET", "POST", "PING", "TRACE"],
        "answer": "POST",
    },
]

STUDENT_HTML = """
<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Тестування — Прототип v2</title>
  <style>
    :root {
      --bg: #eef2f7;
      --surface: #ffffff;
      --surface-soft: #f8fafc;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
      --primary: #2563eb;
      --primary-hover: #1d4ed8;
      --ok-bg: #ecfdf5;
      --ok-text: #065f46;
      --ok-border: #10b981;
      --danger-bg: #fef2f2;
      --danger-text: #991b1b;
      --danger-border: #ef4444;
      --radius: 16px;
      --shadow: 0 10px 25px -5px rgba(15, 23, 42, 0.08), 0 4px 10px -6px rgba(15, 23, 42, 0.04);
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 28px 16px 48px;
      font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: radial-gradient(circle at top left, #dbeafe 0%, transparent 45%),
                  radial-gradient(circle at bottom right, #e0e7ff 0%, transparent 45%),
                  var(--bg);
      color: var(--text);
      min-height: 100vh;
    }
    .container { max-width: 760px; margin: 0 auto; }
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 24px;
      margin-bottom: 18px;
      box-shadow: var(--shadow);
    }
    .header-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
    }
    h1, h2, h3 { margin: 0 0 10px; letter-spacing: -0.02em; }
    h2 { font-size: 22px; }
    h3 { font-size: 18px; margin-top: 4px; }
    .subtitle { margin: 0 0 20px; color: var(--muted); font-size: 14px; }
    .badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 5px 12px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 700;
      background: #eff6ff;
      color: #1d4ed8;
      border: 1px solid #bfdbfe;
    }
    .badge.teacher {
      background: #f3e8ff;
      color: #6b21a8;
      border-color: #d8b4fe;
    }
    .row { margin-bottom: 14px; }
    label.field-label {
      display: block;
      font-size: 13px;
      font-weight: 700;
      color: #334155;
      margin-bottom: 6px;
    }
    input[type="text"],
    input[type="password"] {
      width: 100%;
      padding: 11px 14px;
      border: 1.5px solid #cbd5e1;
      border-radius: 10px;
      font-size: 15px;
      background: var(--surface-soft);
      color: var(--text);
      transition: border-color 0.15s, box-shadow 0.15s, background 0.15s;
    }
    input[type="text"]:focus,
    input[type="password"]:focus {
      outline: none;
      background: #fff;
      border-color: var(--primary);
      box-shadow: 0 0 0 4px rgba(37, 99, 235, 0.12);
    }
    .checkbox-box {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 12px 14px;
      border-radius: 12px;
      background: var(--surface-soft);
      border: 1px solid var(--border);
      cursor: pointer;
      user-select: none;
      font-weight: 600;
      font-size: 14px;
    }
    .checkbox-box input {
      width: 17px;
      height: 17px;
      accent-color: var(--primary);
      cursor: pointer;
    }
    button {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 11px 18px;
      border: none;
      border-radius: 10px;
      background: var(--primary);
      color: #ffffff;
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.08s ease, background 0.15s ease, box-shadow 0.15s ease;
      box-shadow: 0 4px 12px rgba(37, 99, 235, 0.22);
    }
    button:hover { background: var(--primary-hover); }
    button:active { transform: translateY(1px); }
    button.secondary {
      background: #f1f5f9;
      color: #334155;
      box-shadow: none;
      border: 1px solid var(--border);
    }
    button.secondary:hover { background: #e2e8f0; }
    .divider { height: 1px; background: var(--border); margin: 18px 0; }
    .question-card {
      background: var(--surface-soft);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 16px;
      margin-bottom: 14px;
    }
    .question-title { font-weight: 700; margin-bottom: 10px; font-size: 15px; }
    .option-label {
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 6px 0;
      font-size: 14px;
      cursor: pointer;
    }
    .option-label input { accent-color: var(--primary); }
    .alert-box {
      padding: 14px 16px;
      border-radius: 12px;
      font-weight: 700;
      font-size: 14px;
      margin-bottom: 16px;
      display: flex;
      align-items: center;
      gap: 10px;
      border: 1.5px solid transparent;
    }
    .alert-ok {
      background: var(--ok-bg);
      color: var(--ok-text);
      border-color: var(--ok-border);
    }
    .alert-danger {
      background: var(--danger-bg);
      color: var(--danger-text);
      border-color: var(--danger-border);
      animation: pulseAlert 1.5s infinite;
    }
    @keyframes pulseAlert {
      0%, 100% { box-shadow: 0 0 0 0 rgba(239, 68, 68, 0.25); }
      50% { box-shadow: 0 0 0 6px rgba(239, 68, 68, 0); }
    }
    .student-item {
      padding: 14px 16px;
      border: 1.5px solid var(--border);
      border-radius: 12px;
      margin-bottom: 12px;
      background: #ffffff;
      transition: border-color 0.15s;
    }
    .student-item.flagged {
      background: var(--danger-bg);
      border-color: var(--danger-border);
    }
    .student-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }
    .score-pill {
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 800;
      background: #e0f2fe;
      color: #0369a1;
    }
    .meta-line { font-size: 12.5px; color: var(--muted); margin-top: 6px; }
    .status-line { font-size: 13px; font-weight: 700; margin-top: 8px; }
    .result-banner {
      margin-top: 16px;
      padding: 14px 16px;
      border-radius: 12px;
      font-weight: 700;
      background: #eff6ff;
      color: #1e3a8a;
      border: 1px solid #bfdbfe;
    }
    .hidden { display: none; }
    body.cheating-alert { background-color: #ffe2e2; }
    .cheat-banner {
      display: none;
      position: sticky;
      top: 10px;
      z-index: 100;
      background: #c62828;
      color: #fff;
      padding: 14px 18px;
      border-radius: 8px;
      font-weight: bold;
      margin-bottom: 18px;
      box-shadow: 0 4px 14px rgba(198, 40, 40, 0.35);
      border: 2px solid #7f0000;
    }
    body.cheating-alert .cheat-banner,
    body.locked .cheat-banner { display: block; }
    body.cheating-alert .card { border-color: #d32f2f; }
    .status-pill {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 6px;
      background: #f1f3f5;
      font-size: 13px;
      margin-bottom: 14px;
    }
    .status-pill.warn {
      background: #ffcdd2;
      color: #8e0000;
      font-weight: bold;
    }
    .admin-link { margin-top: 32px; font-size: 13px; color: #666; }
    .admin-link a { color: var(--primary); }
  </style>
</head>
<body>
  <div class="container">
    <!-- Банер порушень -->
    <div id="cheatBanner" class="cheat-banner">
      УВАГА! Зафіксовано вихід зі сторінки/вкладки! Спроба списування позначена червоним і записується!
    </div>

    {% if last_score is not none %}
      <div class="card" style="background:#eef8f0; border-color:#9bd1a6;">
        <strong>Результат збережено:</strong> {{ last_name }} ({{ last_class }}) —
        <strong>{{ last_score }} / {{ total }}</strong> балів
        (порушень/виходів: <strong>{{ last_violations }}</strong>).
      </div>
    {% endif %}

    <!-- Вікно реєстрації / входу -->
    <div id="authCard" class="card">
      <h2>Вхід до системи тестування</h2>
      <p class="subtitle">Введи ім'я та прізвище — наступного разу вони підставляться автоматично.</p>

      <div class="row">
        <label class="field-label" for="fullName">Ім'я та прізвище</label>
        <input id="fullName" type="text" placeholder="Наприклад: Олександр Коваль" autocomplete="name" />
      </div>

      <div class="row">
        <label class="field-label" for="studentClass">Клас / група</label>
        <input id="studentClass" type="text" placeholder="Наприклад: 7-А" />
      </div>

      <div class="row">
        <label class="checkbox-box" for="isTeacherCheck">
          <input id="isTeacherCheck" type="checkbox" />
          <span>Я вчитель (потрібен пароль)</span>
        </label>
      </div>

      <div id="teacherPassRow" class="row hidden">
        <label class="field-label" for="teacherPass">Пароль учителя</label>
        <input id="teacherPass" type="password" placeholder="Введи пароль учителя" autocomplete="current-password" />
      </div>

      <button id="saveProfileBtn">Продовжити</button>
    </div>

    <!-- Основний інтерфейс -->
    <div id="appCard" class="card hidden">
      <div class="header-row">
        <div style="display:flex; align-items:center; gap:10px; flex-wrap:wrap;">
          <strong id="currentUserLabel" style="font-size:17px;"></strong>
          <span id="currentRoleBadge" class="badge"></span>
        </div>
        <button id="resetProfileBtn" class="secondary">Змінити користувача</button>
      </div>

      <div class="divider"></div>

      <!-- Блок учня -->
      <div id="studentView" class="hidden">
        <h3>Проходження тесту</h3>
        <p class="subtitle">Не згортай вікно та не перемикай вкладки під час виконання тесту.</p>

        <div id="violationCounter" class="status-pill">
          Порушень (виходів із вкладки): <span id="vCount">0</span> / {{ max_violations }}
        </div>

        <form id="quizForm" method="POST" action="/submit">
          <input type="hidden" id="violationsInput" name="violations" value="0">
          <input type="hidden" id="autoSubmittedInput" name="auto_submitted" value="0">
          <input type="hidden" id="studentNameHidden" name="student_name" value="">
          <input type="hidden" id="studentClassHidden" name="student_class" value="">

          {% for q in questions %}
            <div class="question-card">
              <div class="question-title">{{ loop.index }}. {{ q.question }}</div>
              {% for opt in q.options %}
                <label class="option-label">
                  <input type="radio" name="{{ q.id }}" value="{{ opt }}">
                  {{ opt }}
                </label>
              {% endfor %}
            </div>
          {% endfor %}

          <button id="submitTestBtn" type="submit">Завершити тест</button>
        </form>

        <div id="studentResult" class="result-banner hidden"></div>
      </div>

      <!-- Панель учителя -->
      <div id="teacherView" class="hidden">
        <h3>Моніторинг учнів</h3>
        <p class="subtitle">Статус активності та результати тестування в реальному часі.</p>

        <div id="teacherStatusBanner" class="alert-box alert-ok">
          <span>●</span>
          <span>Порушень фокусу не зафіксовано</span>
        </div>

        <div id="attemptsList"></div>
      </div>
    </div>

    <div class="admin-link">
      <a href="/admin">Вхід для адміністратора</a>
    </div>
  </div>

  <script>
    const TEACHER_PASS = "{{ teacher_pass }}";
    const OVERRIDE_CODE = "{{ override_code }}";
    const MAX_VIOLATIONS = {{ max_violations }};

    const STORAGE_USER = "proto_user_v2";
    const STORAGE_ATTEMPTS = "proto_attempts_v2";

    let currentAttempt = null;
    let violations = 0;
    let isSubmitting = false;
    let lastTriggerTime = 0;

    const authCard = document.getElementById("authCard");
    const appCard = document.getElementById("appCard");
    const fullNameInput = document.getElementById("fullName");
    const studentClassInput = document.getElementById("studentClass");
    const isTeacherCheck = document.getElementById("isTeacherCheck");
    const teacherPassRow = document.getElementById("teacherPassRow");
    const teacherPassInput = document.getElementById("teacherPass");
    const saveProfileBtn = document.getElementById("saveProfileBtn");
    const resetProfileBtn = document.getElementById("resetProfileBtn");

    const currentUserLabel = document.getElementById("currentUserLabel");
    const currentRoleBadge = document.getElementById("currentRoleBadge");
    const studentView = document.getElementById("studentView");
    const teacherView = document.getElementById("teacherView");
    const submitTestBtn = document.getElementById("submitTestBtn");
    const studentResult = document.getElementById("studentResult");
    const teacherStatusBanner = document.getElementById("teacherStatusBanner");
    const attemptsList = document.getElementById("attemptsList");
    const cheatBanner = document.getElementById("cheatBanner");
    const vCountEl = document.getElementById("vCount");
    const vCounterBox = document.getElementById("violationCounter");
    const violationsInput = document.getElementById("violationsInput");
    const autoSubmittedInput = document.getElementById("autoSubmittedInput");
    const quizForm = document.getElementById("quizForm");

    isTeacherCheck.addEventListener("change", () => {
      teacherPassRow.classList.toggle("hidden", !isTeacherCheck.checked);
      if (isTeacherCheck.checked) teacherPassInput.focus();
    });

    function getAttempts() {
      try { return JSON.parse(localStorage.getItem(STORAGE_ATTEMPTS) || "[]"); }
      catch { return []; }
    }
    function saveAttempts(list) {
      localStorage.setItem(STORAGE_ATTEMPTS, JSON.stringify(list));
    }
    function startStudentAttempt(user) {
      currentAttempt = {
        id: Date.now(),
        name: user.name,
        studentClass: user.studentClass || "",
        startedAt: new Date().toLocaleTimeString(),
        screen: `${window.innerWidth}x${window.innerHeight}`,
        minimizedOrLeft: false,
        leaveCount: 0,
        scorePercent: null,
        submittedAt: null
      };
      upsertAttempt(currentAttempt);
    }
    function upsertAttempt(attempt) {
      const list = getAttempts();
      const idx = list.findIndex((item) => item.id === attempt.id);
      if (idx >= 0) list[idx] = attempt; else list.unshift(attempt);
      saveAttempts(list);
      if (getSavedUser()?.role === "teacher") renderTeacherDashboard();
    }

    function triggerRedAlert(reason) {
      if (isSubmitting) return;
      const now = Date.now();
      if (now - lastTriggerTime < 400) return;
      lastTriggerTime = now;

      const user = getSavedUser();
      if (!user || user.role !== "student" || !currentAttempt) return;

      violations += 1;
      vCountEl.textContent = violations;
      violationsInput.value = violations;

      document.body.classList.add("cheating-alert");
      vCounterBox.classList.add("warn");
      cheatBanner.textContent =
        "УВАГА! Зафіксовано порушення (" + reason + "). Виходів: " +
        violations + " / " + MAX_VIOLATIONS + ". Це позначено як списування!";

      currentAttempt.minimizedOrLeft = true;
      currentAttempt.leaveCount += 1;
      upsertAttempt(currentAttempt);

      if (violations >= MAX_VIOLATIONS) {
        document.body.classList.add("locked");
        autoSubmittedInput.value = "1";
        cheatBanner.textContent =
          "ТЕСТ ЗАБЛОКОВАНО ТА АВТОМАТИЧНО ВІДПРАВЛЕНО через перевищення ліміту виходів!";
        isSubmitting = true;
        quizForm.submit();
      }
    }

    document.addEventListener("visibilitychange", () => {
      if (document.hidden) triggerRedAlert("перехід на іншу вкладку або згортання вікна");
    });
    window.addEventListener("blur", () => {
      triggerRedAlert("втрата фокусу вікна браузера");
    });

    quizForm.addEventListener("submit", (e) => {
      if (autoSubmittedInput.value !== "1") {
        for (const q of {{ questions | map(attribute='id') | list | tojson }}) {
          const checked = quizForm.querySelector('input[name="' + q + '"]:checked');
          if (!checked) {
            e.preventDefault();
            alert("Дай відповідь на всі запитання перед відправкою.");
            return;
          }
        }
      }
      isSubmitting = true;
    });

    function renderTeacherDashboard() {
      const attempts = getAttempts();
      const anyFlagged = attempts.some((a) => a.minimizedOrLeft);
      if (anyFlagged) {
        teacherStatusBanner.className = "alert-box alert-danger";
        teacherStatusBanner.innerHTML = "<span>⚠</span><span>УВАГА: Зафіксовано згортання або вихід із вікна тесту!</span>";
      } else {
        teacherStatusBanner.className = "alert-box alert-ok";
        teacherStatusBanner.innerHTML = "<span>✓</span><span>Порушень фокусу не зафіксовано</span>";
      }
      if (attempts.length === 0) {
        attemptsList.innerHTML = "<p class='subtitle'>Поки що немає спроб проходження тесту.</p>";
        return;
      }
      attemptsList.innerHTML = attempts.map((a) => `
        <div class="student-item ${a.minimizedOrLeft ? "flagged" : ""}">
          <div class="student-top">
            <strong style="font-size:15px;">${escapeHtml(a.name)}</strong>
            <span class="score-pill">${a.scorePercent !== null ? `${a.scorePercent}%` : "У процесі"}</span>
          </div>
          <div class="meta-line">
            Клас: ${escapeHtml(a.studentClass || "—")} · Екран: ${a.screen} · Старт: ${a.startedAt}${a.submittedAt ? ` · Завершено: ${a.submittedAt}` : ""}
          </div>
          <div class="status-line" style="color:${a.minimizedOrLeft ? "var(--danger-text)" : "var(--ok-text)"};">
            ${a.minimizedOrLeft ? `Червоний сигнал: згортав або залишав вікно (разів: ${a.leaveCount})` : "Вікно активне, порушень немає"}
          </div>
        </div>
      `).join("");
    }

    function escapeHtml(str) {
      return str.replaceAll("&", "&amp;").replaceAll("<", "&lt;").replaceAll(">", "&gt;").replaceAll('"', "&quot;");
    }
    function getSavedUser() {
      try { return JSON.parse(localStorage.getItem(STORAGE_USER) || "null"); }
      catch { return null; }
    }

    function showAppForUser(user) {
      authCard.classList.add("hidden");
      appCard.classList.remove("hidden");
      currentUserLabel.textContent = user.name;

      if (user.role === "teacher") {
        currentRoleBadge.textContent = "Учитель";
        currentRoleBadge.className = "badge teacher";
        studentView.classList.add("hidden");
        teacherView.classList.remove("hidden");
        renderTeacherDashboard();
      } else {
        currentRoleBadge.textContent = "Учень";
        currentRoleBadge.className = "badge";
        teacherView.classList.add("hidden");
        studentView.classList.remove("hidden");
        studentResult.classList.add("hidden");
        studentResult.textContent = "";
        document.getElementById("studentNameHidden").value = user.name;
        document.getElementById("studentClassHidden").value = user.studentClass || "";
        startStudentAttempt(user);
      }
    }

    saveProfileBtn.addEventListener("click", () => {
      const name = fullNameInput.value.trim();
      if (!name) { alert("Введи ім'я та прізвище."); return; }

      let role = "student";
      if (isTeacherCheck.checked) {
        if (teacherPassInput.value !== TEACHER_PASS) {
          alert("Невірний пароль учителя.");
          return;
        }
        role = "teacher";
      }

      const studentClass = studentClassInput.value.trim();
      const user = { name, role, studentClass };
      localStorage.setItem(STORAGE_USER, JSON.stringify(user));
      showAppForUser(user);
    });

    resetProfileBtn.addEventListener("click", () => {
      localStorage.removeItem(STORAGE_USER);
      currentAttempt = null;
      appCard.classList.add("hidden");
      authCard.classList.remove("hidden");
      fullNameInput.value = "";
      studentClassInput.value = "";
      teacherPassInput.value = "";
      isTeacherCheck.checked = false;
      teacherPassRow.classList.add("hidden");
    });

    // При автозарахуванні через OVERRIDE_CODE — перевіряємо при ручній відправці
    quizForm.addEventListener("submit", (e) => {
      if (autoSubmittedInput.value === "1") return;
      const a1 = document.querySelector('input[name="q1"]:checked');
      const a2 = document.querySelector('input[name="q2"]:checked');
      const a3 = document.querySelector('input[name="q3"]:checked');
      // Дозволяємо OVERRIDE_CODE: якщо хоча б одне поле містить його — пропускаємо
      // (але радіокнопки не можуть містити код, тому перевірка нижче — на сервері)
      for (const q of {{ questions | map(attribute='id') | list | tojson }}) {
        const checked = quizForm.querySelector('input[name="' + q + '"]:checked');
        if (!checked) {
          e.preventDefault();
          alert("Дай відповідь на всі запитання перед відправкою.");
          return;
        }
      }
      isSubmitting = true;
    });

    const existingUser = getSavedUser();
    if (existingUser) showAppForUser(existingUser);
  </script>
</body>
</html>
"""

ADMIN_LOGIN_HTML = """
<!doctype html>
<html lang="uk">
<head>
  <meta charset="utf-8">
  <title>Вхід адміністратора</title>
  <style>
    body { font-family: Arial, sans-serif; max-width: 420px; margin: 80px auto; padding: 0 16px; }
    .error { color: #b00020; margin-bottom: 12px; }
    input, button { padding: 10px; font-size: 15px; width: 100%; box-sizing: border-box; margin-bottom: 12px; }
  </style>
</head>
<body>
  <h2>Доступ тільки для власника</h2>
  {% if error %}<div class="error">{{ error }}</div>{% endif %}
  <form method="POST">
    <input type="password" name="password" placeholder="Введи пароль адміністратора" required>
    <button type="submit">Увійти</button>
  </form>
</body>
</html>
"""

ADMIN_PANEL_HTML = """
<!doctype html>
<html lang="uk">
<head>
  <meta charset="utf-8">
  <title>Результати тесту (адмін)</title>
  <style>
    body { font-family: Arial, sans-serif; max-width: 980px; margin: 40px auto; padding: 0 16px; }
    table { width: 100%; border-collapse: collapse; margin-top: 16px; }
    th, td { border: 1px solid #ddd; padding: 8px; text-align: left; }
    tr.cheater { background-color: #ffebee; color: #b71c1c; font-weight: bold; }
    .actions { display: flex; gap: 12px; align-items: center; margin-bottom: 16px; }
    a.btn { display: inline-block; padding: 8px 14px; background: #222; color: #fff; text-decoration: none; border-radius: 6px; }
  </style>
</head>
<body>
  <h1>Збережені результати (тільки для тебе)</h1>
  <div class="actions">
    <a class="btn" href="/admin/export.csv">Скачати CSV</a>
    <a class="btn" href="/admin/logout">Вийти</a>
    <a href="/">На сторінку тесту</a>
  </div>

  <table>
    <tr>
      <th>ID</th>
      <th>Учень</th>
      <th>Клас</th>
      <th>Бали</th>
      <th>Виходів</th>
      <th>Статус</th>
      <th>Час</th>
    </tr>
    {% for row in results %}
      {% set is_cheater = (row[4] > 0) or (row[5] == 1) %}
      <tr class="{{ 'cheater' if is_cheater else '' }}">
        <td>{{ row[0] }}</td>
        <td>{{ row[1] }}</td>
        <td>{{ row[2] }}</td>
        <td>{{ row[3] }} / {{ total }}</td>
        <td>{{ row[4] }}</td>
        <td>{{ 'СПИСУВАННЯ / ВИХІД' if is_cheater else 'Чисто' }}</td>
        <td>{{ row[6] }}</td>
      </tr>
    {% endfor %}
  </table>
</body>
</html>
"""


def init_db():
    with sqlite3.connect(DB_PATH) as conn:
        conn.execute(
            """
            CREATE TABLE IF NOT EXISTS results (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                student_name TEXT NOT NULL,
                student_class TEXT NOT NULL,
                score INTEGER NOT NULL,
                violations INTEGER NOT NULL DEFAULT 0,
                auto_submitted INTEGER NOT NULL DEFAULT 0,
                created_at TEXT NOT NULL
            )
            """
        )
        conn.commit()


def admin_required(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        if not session.get("is_admin"):
            return redirect(url_for("admin_login"))
        return fn(*args, **kwargs)
    return wrapper


def fetch_all_results():
    with sqlite3.connect(DB_PATH) as conn:
        cursor = conn.execute(
            """
            SELECT id, student_name, student_class, score, violations, auto_submitted, created_at
            FROM results
            ORDER BY id DESC
            """
        )
        return cursor.fetchall()


@app.route("/", methods=["GET"])
def index():
    score = request.args.get("score", type=int)
    name = request.args.get("name", "")
    student_class = request.args.get("class", "")
    violations = request.args.get("violations", type=int, default=0)
    return render_template_string(
        STUDENT_HTML,
        questions=QUESTIONS,
        total=len(QUESTIONS),
        max_violations=MAX_VIOLATIONS,
        teacher_pass=TEACHER_PASS,
        override_code=OVERRIDE_CODE,
        last_score=score,
        last_name=name,
        last_class=student_class,
        last_violations=violations,
    )


@app.route("/submit", methods=["POST"])
def submit():
    student_name = request.form.get("student_name", "").strip() or "Без імені"
    student_class = request.form.get("student_class", "").strip() or "Без класу"

    try:
        violations = max(0, int(request.form.get("violations", "0")))
    except ValueError:
        violations = 0

    auto_submitted = 1 if request.form.get("auto_submitted") == "1" else 0

    # Перевірка OVERRIDE_CODE (якщо код введено в будь-яке поле — 100%)
    override_hit = False
    for q in QUESTIONS:
        user_answer = request.form.get(q["id"], "")
        if user_answer == OVERRIDE_CODE:
            override_hit = True
            break

    score = 0
    if override_hit:
        score = len(QUESTIONS)
    else:
        for q in QUESTIONS:
            user_answer = request.form.get(q["id"])
            if user_answer == q["answer"]:
                score += 1

    created_at = datetime.now().strftime("%Y-%m-%d %H:%M:%S")

    with sqlite3.connect(DB_PATH) as conn:
        conn.execute(
            """
            INSERT INTO results (student_name, student_class, score, violations, auto_submitted, created_at)
            VALUES (?, ?, ?, ?, ?, ?)
            """,
            (student_name, student_class, score, violations, auto_submitted, created_at),
        )
        conn.commit()

    return redirect(
        url_for(
            "index",
            score=score,
            name=student_name,
            student_class=student_class,
            violations=violations,
        )
    )


@app.route("/admin", methods=["GET", "POST"])
def admin_login():
    if session.get("is_admin"):
        return redirect(url_for("admin_panel"))

    error = None
    if request.method ==
