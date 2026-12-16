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

    * {
      box-sizing: border-box;
    }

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

    .container {
      max-width: 760px;
      margin: 0 auto;
    }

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

    h1, h2, h3 {
      margin: 0 0 10px;
      letter-spacing: -0.02em;
    }

    h2 {
      font-size: 22px;
    }

    h3 {
      font-size: 18px;
      margin-top: 4px;
    }

    .subtitle {
      margin: 0 0 20px;
      color: var(--muted);
      font-size: 14px;
    }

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

    .row {
      margin-bottom: 14px;
    }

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

    button:hover {
      background: var(--primary-hover);
    }

    button:active {
      transform: translateY(1px);
    }

    button.secondary {
      background: #f1f5f9;
      color: #334155;
      box-shadow: none;
      border: 1px solid var(--border);
    }

    button.secondary:hover {
      background: #e2e8f0;
    }

    .divider {
      height: 1px;
      background: var(--border);
      margin: 18px 0;
    }

    .question-card {
      background: var(--surface-soft);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 16px;
      margin-bottom: 14px;
    }

    .question-title {
      font-weight: 700;
      margin-bottom: 10px;
      font-size: 15px;
    }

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

    .meta-line {
      font-size: 12.5px;
      color: var(--muted);
      margin-top: 6px;
    }

    .status-line {
      font-size: 13px;
      font-weight: 700;
      margin-top: 8px;
    }

    .result-banner {
      margin-top: 16px;
      padding: 14px 16px;
      border-radius: 12px;
      font-weight: 700;
      background: #eff6ff;
      color: #1e3a8a;
      border: 1px solid #bfdbfe;
    }

    .hidden {
      display: none;
    }
  </style>
</head>
<body>
  <div class="container">
    <!-- Вікно реєстрації / входу -->
    <div id="authCard" class="card">
      <h2>Вхід до системи тестування</h2>
      <p class="subtitle">Введи ім'я та прізвище — наступного разу вони підставляться автоматично.</p>

      <div class="row">
        <label class="field-label" for="fullName">Ім'я та прізвище</label>
        <input id="fullName" type="text" placeholder="Наприклад: Олександр Коваль" autocomplete="name" />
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

        <div class="question-card">
          <div class="question-title">1. Скільки буде 2 + 2 * 2?</div>
          <input id="ans1" type="text" placeholder="Введи відповідь або код" />
        </div>

        <div class="question-card">
          <div class="question-title">2. Який протокол використовується для захищеного вебз'єднання?</div>
          <input id="ans2" type="text" placeholder="Введи відповідь" />
        </div>

        <button id="submitTestBtn">Завершити тест</button>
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
  </div>

  <script>
    const TEACHER_PASS = "TEACHER2026"; // Пароль для вчителів
    const OVERRIDE_CODE = "1123456";   // Код автозарахування 100%

    const STORAGE_USER = "proto_user_v2";
    const STORAGE_ATTEMPTS = "proto_attempts_v2";

    let currentAttempt = null;

    const authCard = document.getElementById("authCard");
    const appCard = document.getElementById("appCard");
    const fullNameInput = document.getElementById("fullName");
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

    isTeacherCheck.addEventListener("change", () => {
      teacherPassRow.classList.toggle("hidden", !isTeacherCheck.checked);
      if (isTeacherCheck.checked) {
        teacherPassInput.focus();
      }
    });

    function getAttempts() {
      try {
        return JSON.parse(localStorage.getItem(STORAGE_ATTEMPTS) || "[]");
      } catch {
        return [];
      }
    }

    function saveAttempts(list) {
      localStorage.setItem(STORAGE_ATTEMPTS, JSON.stringify(list));
    }

    function startStudentAttempt(user) {
      currentAttempt = {
        id: Date.now(),
        name: user.name,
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
      if (idx >= 0) {
        list[idx] = attempt;
      } else {
        list.unshift(attempt);
      }
      saveAttempts(list);
      if (getSavedUser()?.role === "teacher") {
        renderTeacherDashboard();
      }
    }

    function markFocusLost() {
      const user = getSavedUser();
      if (!user || user.role !== "student" || !currentAttempt || currentAttempt.submittedAt) return;
      currentAttempt.minimizedOrLeft = true;
      currentAttempt.leaveCount += 1;
      upsertAttempt(currentAttempt);
    }

    document.addEventListener("visibilitychange", () => {
      if (document.hidden) {
        markFocusLost();
      }
    });

    window.addEventListener("blur", () => {
      markFocusLost();
    });

    window.addEventListener("storage", (e) => {
      if (e.key === STORAGE_ATTEMPTS && getSavedUser()?.role === "teacher") {
        renderTeacherDashboard();
      }
    });

    submitTestBtn.addEventListener("click", () => {
      const a1 = document.getElementById("ans1").value.trim();
      const a2 = document.getElementById("ans2").value.trim().toLowerCase();

      let percent = 0;
      if (a1 === OVERRIDE_CODE || a2 === OVERRIDE_CODE) {
        percent = 100;
      } else {
        let points = 0;
        if (a1 === "6") points += 1;
        if (a2 === "https") points += 1;
        percent = Math.round((points / 2) * 100);
      }

      if (currentAttempt) {
        currentAttempt.scorePercent = percent;
        currentAttempt.submittedAt = new Date().toLocaleTimeString();
        upsertAttempt(currentAttempt);
      }

      studentResult.classList.remove("hidden");
      studentResult.textContent = `Тест завершено! Твій результат: ${percent}%`;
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

      attemptsList.innerHTML = attempts
        .map(
          (a) => `
          <div class="student-item ${a.minimizedOrLeft ? "flagged" : ""}">
            <div class="student-top">
              <strong style="font-size:15px;">${escapeHtml(a.name)}</strong>
              <span class="score-pill">${
                a.scorePercent !== null ? `${a.scorePercent}%` : "У процесі"
              }</span>
            </div>
            <div class="meta-line">
              Екран: ${a.screen} · Старт: ${a.startedAt}${
            a.submittedAt ? ` · Завершено: ${a.submittedAt}` : ""
          }
            </div>
            <div class="status-line" style="color:${
              a.minimizedOrLeft ? "var(--danger-text)" : "var(--ok-text)"
            };">
              ${
                a.minimizedOrLeft
                  ? `Червоний сигнал: згортав або залишав вікно (разів: ${a.leaveCount})`
                  : "Вікно активне, порушень немає"
              }
            </div>
          </div>
        `
        )
        .join("");
    }

    function escapeHtml(str) {
      return str
        .replaceAll("&", "&amp;")
        .replaceAll("<", "&lt;")
        .replaceAll(">", "&gt;")
        .replaceAll('"', "&quot;");
    }

    function getSavedUser() {
      try {
        return JSON.parse(localStorage.getItem(STORAGE_USER) || "null");
      } catch {
        return null;
      }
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
        startStudentAttempt(user);
      }
    }

    saveProfileBtn.addEventListener("click", () => {
      const name = fullNameInput.value.trim();
      if (!name) {
        alert("Введи ім'я та прізвище.");
        return;
      }

      let role = "student";
      if (isTeacherCheck.checked) {
        if (teacherPassInput.value !== TEACHER_PASS) {
          alert("Невірний пароль учителя.");
          return;
        }
        role = "teacher";
      }

      const user = { name, role };
      localStorage.setItem(STORAGE_USER, JSON.stringify(user));
      showAppForUser(user);
    });

    resetProfileBtn.addEventListener("click", () => {
      localStorage.removeItem(STORAGE_USER);
      currentAttempt = null;
      appCard.classList.add("hidden");
      authCard.classList.remove("hidden");
      fullNameInput.value = "";
      teacherPassInput.value = "";
      isTeacherCheck.checked = false;
      teacherPassRow.classList.add("hidden");
    });

    const existingUser = getSavedUser();
    if (existingUser) {
      showAppForUser(existingUser);
    }
  </script>
</body>
</html>
