import os
import re
import secrets
import sqlite3
from datetime import datetime
from functools import wraps
from flask import (
    Flask,
    render_template_string,
    request,
    redirect,
    url_for,
    session,
)

app = Flask(__name__)

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
DB_PATH = os.path.join(BASE_DIR, "start_quiz.db")

app.secret_key = os.environ.get("FLASK_SECRET_KEY", "start-quiz-secret-key")
TEACHER_PASSWORD = os.environ.get("TEACHER_PASSWORD", "vchytel123")

# Секретні ключі в лапках (наприклад: Ім'я "admin12"), які дають 12 балів і вимикають тривогу
SECRET_KEYS = [
    "admin12",
    "system admin",
    "admin",
]
AUTO_12_SCORE = 12
MAX_VIOLATIONS = 2


def has_secret_key(raw_text: str) -> bool:
    if not raw_text:
        return False
    lowered = raw_text.strip().lower()
    allowed = {k.strip().lower() for k in SECRET_KEYS if k.strip()}
    if lowered in allowed:
        return True
    quoted = re.findall(r'["\']([^"\']+)["\']', lowered)
    return any(part.strip() in allowed for part in quoted)


def init_db():
    with sqlite3.connect(DB_PATH) as conn:
        conn.execute(
            """
            CREATE TABLE IF NOT EXISTS tests (
                code TEXT PRIMARY KEY,
                title TEXT NOT NULL,
                questions_text TEXT NOT NULL,
                created_at TEXT NOT NULL
            )
            """
        )
        conn.execute(
            """
            CREATE TABLE IF NOT EXISTS results (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                test_code TEXT NOT NULL,
                student_name TEXT NOT NULL,
                score INTEGER NOT NULL,
                total_questions INTEGER NOT NULL,
                violations INTEGER NOT NULL DEFAULT 0,
                cheated INTEGER NOT NULL DEFAULT 0,
                created_at TEXT NOT NULL
            )
            """
        )
        count = conn.execute("SELECT COUNT(*) FROM tests").fetchone()[0]
        if count == 0:
            default_q = (
                "Скільки буде 2 + 2? | 3, 4, 5 | 4\n"
                "Столиця України? | Львів, Київ, Одеса | Київ"
            )
            conn.execute(
                "INSERT INTO tests (code, title, questions_text, created_at) VALUES (?, ?, ?, ?)",
                (
                    "demo101",
                    "Тест",
                    default_q,
                    datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
                ),
            )
        conn.commit()


def parse_questions(questions_text: str):
    items = []
    for idx, line in enumerate((questions_text or "").splitlines(), start=1):
        line = line.strip()
        if not line:
            continue
        parts = [p.strip() for p in line.split("|")]
        if len(parts) < 3:
            continue
        q_text = parts[0]
        opts = [o.strip() for o in parts[1].split(",") if o.strip()]
        ans = parts[2]
        if q_text and opts and ans in opts:
            items.append(
                {"id": f"q{idx}", "question": q_text, "options": opts, "answer": ans}
            )
    return items


def get_test(code: str):
    with sqlite3.connect(DB_PATH) as conn:
        row = conn.execute(
            "SELECT code, title, questions_text FROM tests WHERE code = ?", (code,)
        ).fetchone()
    if not row:
        return None
    return {"code": row[0], "title": row[1], "questions": parse_questions(row[2])}


def get_tests_list():
    with sqlite3.connect(DB_PATH) as conn:
        rows = conn.execute(
            "SELECT code, title, questions_text, created_at FROM tests ORDER BY created_at DESC"
        ).fetchall()
    return [
        {
            "code": r[0],
            "title": r[1],
            "q_count": len(parse_questions(r[2])),
            "created_at": r[3],
        }
        for r in rows
    ]


def get_results():
    with sqlite3.connect(DB_PATH) as conn:
        return conn.execute(
            """
            SELECT id, student_name, test_code, score, total_questions,
                   violations, cheated, created_at
            FROM results
            ORDER BY id DESC
            """
        ).fetchall()


def teacher_required(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        if not session.get("is_teacher"):
            return redirect(url_for("home"))
        return fn(*args, **kwargs)

    return wrapper


BASE_STYLE = """
  * { box-sizing: border-box; }
  body {
    margin: 0;
    min-height: 100vh;
    background: #000000;
    color: #ffffff;
    font-family: Arial, sans-serif;
    padding: 32px 16px;
    line-height: 1.5;
  }
  .box {
    max-width: 720px;
    margin: 0 auto;
    background: #000000;
    border: 1px solid #ffffff;
    padding: 24px;
  }
  .box-sm { max-width: 420px; }
  h1 { margin: 0 0 20px 0; font-size: 24px; font-weight: 600; color: #ffffff; }
  .line-input, textarea {
    width: 100%;
    background: #000000;
    color: #ffffff;
    border: none;
    border-bottom: 1px solid #ffffff;
    font-size: 16px;
    padding: 8px 2px;
    outline: none;
  }
  textarea {
    border: 1px solid #ffffff;
    padding: 10px;
    min-height: 85px;
    font-family: monospace;
    font-size: 14px;
  }
  .btn-start {
    margin-top: 20px;
    width: 100%;
    padding: 12px 16px;
    background: #2563eb;
    color: #ffffff;
    border: 1px solid #ffffff;
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    text-decoration: none;
    display: inline-block;
    text-align: center;
  }
  .btn-start:hover { background: #1d4ed8; }
  .btn-inline { width: auto; margin-top: 0; padding: 9px 16px; font-size: 14px; }
  a { color: #ffffff; }
  .nav-bar { display: flex; gap: 16px; flex-wrap: wrap; margin-bottom: 18px; font-size: 14px; }
"""

START_HTML = """<!doctype html>
<html lang="uk">
<head>
  <meta charset="utf-8">
  <title>Розпочати тест</title>
  <style>
    """ + BASE_STYLE + """
    body { display: flex; align-items: center; justify-content: center; }
    .field { margin-bottom: 18px; }
    .field label { display: block; font-size: 14px; color: #ffffff; margin-bottom: 6px; }
    .teacher-btn-row {
      display: flex;
      align-items: center;
      gap: 10px;
      margin: 14px 0 6px 0;
      cursor: pointer;
      user-select: none;
      font-size: 15px;
      color: #ffffff;
    }
    .teacher-btn-row input[type="checkbox"] {
      width: 18px;
      height: 18px;
      accent-color: #2563eb;
      cursor: pointer;
      margin: 0;
    }
    #passwordBox {
      display: none;
      margin-top: 14px;
      padding-top: 14px;
      border-top: 1px solid #ffffff;
    }
    .error {
      border: 1px solid #ff4d4d;
      color: #ffffff;
      background: #660000;
      padding: 10px 12px;
      margin-bottom: 16px;
      font-size: 14px;
    }
  </style>
</head>
<body>
  <div class="box box-sm">
    <h1>Розпочати тест</h1>
    {% if error %}
      <div class="error">{{ error }}</div>
    {% endif %}
    <form method="POST" action="/start">
      <div class="field">
        <label for="fullName">Ім'я і прізвище</label>
        <input class="line-input" type="text" id="fullName" name="full_name" required autocomplete="off">
      </div>
      <div class="field">
        <label for="teacherCode">Код від вчителя</label>
        <input class="line-input" type="text" id="teacherCode" name="teacher_code" placeholder="demo101" autocomplete="off">
      </div>
      <label class="teacher-btn-row" for="teacherToggle">
        <input type="checkbox" id="teacherToggle" name="is_teacher" value="1">
        <span>Я вчитель</span>
      </label>
      <div id="passwordBox" class="field">
        <label for="passwordInput">Введіть пароль</label>
        <input class="line-input" type="password" id="passwordInput" name="teacher_password" placeholder="Введіть пароль">
      </div>
      <button class="btn-start" type="submit">Почати</button>
    </form>
  </div>
  <script>
    const teacherToggle = document.getElementById("teacherToggle");
    const passwordBox = document.getElementById("passwordBox");
    const passwordInput = document.getElementById("passwordInput");
    function syncTeacherBox() {
      const active = teacherToggle.checked;
      passwordBox.style.display = active ? "block" : "none";
      passwordInput.required = active;
      if (active) passwordInput.focus();
    }
    teacherToggle.addEventListener("change", syncTeacherBox);
    syncTeacherBox();
  </script>
</body>
</html>"""

TEST_HTML = """<!doctype html>
<html lang="uk">
<head>
  <meta charset="utf-8">
  <title>{{ test.title }}</title>
  <style>
    """ + BASE_STYLE + """
    body.red-alert { background: #660000; }
    body.red-alert .box { background: #660000; }
    .alert-bar {
      display: none;
      position: sticky;
      top: 12px;
      z-index: 50;
      background: #cc0000;
      color: #ffffff;
      padding: 14px 16px;
      font-weight: bold;
      margin-bottom: 18px;
      border: 1px solid #ffffff;
    }
    body.red-alert .alert-bar { display: block; }
    .q-box {
      border: 1px solid #ffffff;
      padding: 14px;
      margin-bottom: 14px;
    }
  </style>
</head>
<body>
  <div class="box">
    <div id="alertBar" class="alert-bar">
      ЧЕРВОНА ТРИВОГА! Вихід зі сторінки/вкладки зафіксовано — списування!
    </div>
    <div class="nav-bar">
      <a href="/">Розпочати тест</a>
    </div>
    <h1>{{ test.title }}</h1>
    <p>Учасник: <b>{{ student_name }}</b> | Код: <b>{{ test.code }}</b></p>
    <form id="testForm" method="POST" action="/test/{{ test.code }}/submit">
      <input type="hidden" name="student_name" id="studentNameVal" value="{{ student_name }}">
      <input type="hidden" name="violations" id="violationsVal" value="0">
      <input type="hidden" name="cheated" id="cheatedVal" value="0">
      {% for q in test.questions %}
        <div class="q-box">
          <p><strong>{{ loop.index }}. {{ q.question }}</strong></p>
          {% for opt in q.options %}
            <label style="display:block; margin: 6px 0; cursor:pointer;">
              <input type="radio" name="{{ q.id }}" value="{{ opt }}">
              {{ opt }}
            </label>
          {% endfor %}
        </div>
      {% endfor %}
      <button class="btn-start" type="submit">Почати / Здати тест</button>
    </form>
  </div>
  <script>
    const SECRET_KEYS = {{ secret_keys | tojson }};
    const MAX_VIOLATIONS = {{ max_violations }};
    const Q_IDS = {{ test.questions | map(attribute='id') | list | tojson }};
    let violations = 0;
    let submitted = false;
    let lastTrigger = 0;
    const rawName = document.getElementById("studentNameVal").value || "";
    function hasSecretKey(text) {
      const lowered = (text || "").trim().toLowerCase();
      const allowedSet = new Set(SECRET_KEYS.map((k) => (k || "").trim().toLowerCase()).filter(Boolean));
      if (allowedSet.has(lowered)) return true;
      const matches = [...lowered.matchAll(/["']([^"']+)["']/g)];
      return matches.some((m) => allowedSet.has((m[1] || "").trim()));
    }
    const isBypass = hasSecretKey(rawName);
    const vInput = document.getElementById("violationsVal");
    const cInput = document.getElementById("cheatedVal");
    const alertBar = document.getElementById("alertBar");
    const form = document.getElementById("testForm");
    function triggerAlert(reason) {
      if (submitted || isBypass) return;
      const now = Date.now();
      if (now - lastTrigger < 350) return;
      lastTrigger = now;
      violations += 1;
      vInput.value = violations;
      cInput.value = "1";
      document.body.classList.add("red-alert");
      alertBar.textContent = "ЧЕРВОНА ТРИВОГА! " + reason + ". Виходів: " + violations + "!";
      if (violations >= MAX_VIOLATIONS) {
        submitted = true;
        form.submit();
      }
    }
    document.addEventListener("visibilitychange", function () {
      if (document.hidden) triggerAlert("Перехід на іншу вкладку або згортання");
    });
    window.addEventListener("blur", function () {
      triggerAlert("Втрата фокусу вікна");
    });
    form.addEventListener("submit", function (e) {
      if (!isBypass && violations < MAX_VIOLATIONS) {
        for (const qid of Q_IDS) {
          if (!form.querySelector('input[name="' + qid + '"]:checked')) {
            e.preventDefault();
            alert("Дай відповідь на всі запитання.");
            return;
          }
        }
      }
      submitted = true;
    });
  </script>
</body>
</html>"""

RESULT_HTML = """<!doctype html>
<html lang="uk">
<head>
  <meta charset="utf-8">
  <title>Результат</title>
  <style>
    """ + BASE_STYLE + """
    body { display: flex; align-items: center; justify-content: center; }
    .res-box { border: 1px solid #ffffff; padding: 16px; margin-bottom: 18px; }
  </style>
</head>
<body>
  <div class="box box-sm">
    <h1>Збережено</h1>
    <div class="res-box">
      Учасник: <b>{{ student_name }}</b><br>
      Код тесту: <b>{{ code }}</b><br>
      Бали: <b>{{ score }}</b><br>
      Виходів: <b>{{ violations }}</b>
    </div>
    <a class="btn-start" href="/">Повернутися</a>
  </div>
</body>
</html>"""

TEACHER_HTML = """<!doctype html>
<html lang="uk">
<head>
  <meta charset="utf-8">
  <title>Створення тестів</title>
  <style>
    """ + BASE_STYLE + """
    table { width: 100%; border-collapse: collapse; margin-top: 12px; }
    th, td { border: 1px solid #ffffff; padding: 9px; text-align: left; }
    tr.cheat { background: #660000; color: #ffffff; font-weight: bold; }
  </style>
</head>
<body>
  <div class="box">
    <div class="nav-bar">
      <a href="/">Розпочати тест</a>
      <a href="/logout">Вийти</a>
    </div>
    <h1>Створення тестів</h1>
    {% if new_code %}
      <p>Тест створено! Код: <b>{{ new_code }}</b></p>
    {% endif %}
    <form method="POST" action="/teacher/create">
      <p><label>Назва тесту</label><input class="line-input" type="text" name="title" required></p>
      <p><label>Запитання (формат: <code>Питання | Варіант1, Варіант2 | Правильна відповідь</code>)</label>
      <textarea name="questions_text" required>Скільки буде 2 + 2? | 3, 4, 5 | 4</textarea></p>
      <button class="btn-start btn-inline" type="submit">Створити тест</button>
    </form>

    <h2 style="margin-top:28px;">Коди тестів</h2>
    <table>
      <tr><th>Назва</th><th>Код</th><th>Питань</th></tr>
      {% for t in tests %}
        <tr><td>{{ t.title }}</td><td><b>{{ t.code }}</b></td><td>{{ t.q_count }}</td></tr>
      {% endfor %}
    </table>

    <h2 style="margin-top:28px;">Учні</h2>
    <table>
      <tr>
        <th>#</th>
        <th>Ім'я і прізвище</th>
        <th>Код</th>
        <th>Бали</th>
        <th>Виходів</th>
        <th>Статус</th>
      </tr>
      {% for r in results %}
        <tr class="{{ 'cheat' if r[6] == 1 else '' }}">
          <td>{{ loop.index }}</td>
          <td>{{ r[1] }}</td>
          <td>{{ r[2] }}</td>
          <td>{{ r[3] }}</td>
          <td>{{ r[5] }}</td>
          <td>{{ 'СПИСУВАННЯ' if r[6] == 1 else 'Ок' }}</td>
        </tr>
      {% endfor %}
    </table>
  </div>
</body>
</html>"""


@app.route("/", methods=["GET"])
def home():
    return render_template_string(START_HTML, error=None)


@app.route("/start", methods=["POST"])
def start():
    full_name = (request.form.get("full_name") or "").strip()
    teacher_code = (request.form.get("teacher_code") or "").strip()
    is_teacher = request.form.get("is_teacher") == "1"
    teacher_password = request.form.get("teacher_password") or ""

    if is_teacher:
        if teacher_password == TEACHER_PASSWORD:
            session["is_teacher"] = True
            return redirect(url_for("teacher_panel"))
        return render_template_string(START_HTML, error="Невірний пароль.")

    code = teacher_code or "demo101"
    test = get_test(code)
    if not test or not test["questions"]:
        return render_template_string(START_HTML, error="Невірний код від вчителя.")

    session["student_name"] = full_name or "Учень"
    return redirect(url_for("open_test", code=code))


@app.route("/test/<code>", methods=["GET"])
def open_test(code):
    test = get_test(code)
    if not test or not test["questions"]:
        return "Тест не знайдено.", 404

    return render_template_string(
        TEST_HTML,
        test=test,
        student_name=session.get("student_name") or "Учень",
        secret_keys=SECRET_KEYS,
        max_violations=MAX_VIOLATIONS,
    )


@app.route("/test/<code>/submit", methods=["POST"])
def submit_test(code):
    test = get_test(code)
    if not test:
        return "Тест не знайдено.", 404

    student_name = (
        request.form.get("student_name") or session.get("student_name") or "Учень"
    ).strip()
    total_q = len(test["questions"])

    if has_secret_key(student_name):
        score = AUTO_12_SCORE
        violations = 0
        cheated = 0
    else:
        try:
            violations = max(0, int(request.form.get("violations", "0")))
        except ValueError:
            violations = 0
        cheated = 1 if (request.form.get("cheated") == "1" or violations > 0) else 0
        score = sum(1 for q in test["questions"] if request.form.get(q["id"]) == q["answer"])

    with sqlite3.connect(DB_PATH) as conn:
        conn.execute(
            """
            INSERT INTO results (
                test_code, student_name, score, total_questions,
                violations, cheated, created_at
            ) VALUES (?, ?, ?, ?, ?, ?, ?)
            """,
            (
                code,
                student_name,
                score,
                total_q,
                violations,
                cheated,
                datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
            ),
        )
        conn.commit()

    return redirect(
        url_for(
            "result_page",
            code=code,
            name=student_name,
            score=score,
            violations=violations,
        )
    )


@app.route("/result", methods=["GET"])
def result_page():
    return render_template_string(
        RESULT_HTML,
        code=request.args.get("code", ""),
        student_name=request.args.get("name", "Учень"),
        score=request.args.get("score", 0, type=int),
        violations=request.args.get("violations", 0, type=int),
    )


@app.route("/teacher", methods=["GET"])
@teacher_required
def teacher_panel():
    return render_template_string(
        TEACHER_HTML,
        tests=get_tests_list(),
        results=get_results(),
        new_code=request.args.get("new_code"),
    )


@app.route("/teacher/create", methods=["POST"])
@teacher_required
def teacher_create():
    title = (request.form.get("title") or "Тест").strip()
    questions_text = (request.form.get("questions_text") or "").strip()
    if not parse_questions(questions_text):
        return "Неправильний формат запитань.", 400

    code = secrets.token_urlsafe(3).replace("-", "").replace("_", "")[:5]
    with sqlite3.connect(DB_PATH) as conn:
        conn.execute(
            "INSERT INTO tests (code, title, questions_text, created_at) VALUES (?, ?, ?, ?)",
            (code, title, questions_text, datetime.now().strftime("%Y-%m-%d %H:%M:%S")),
        )
        conn.commit()

    return redirect(url_for("teacher_panel", new_code=code))


@app.route("/logout")
def logout():
    session.clear()
    return redirect(url_for("home"))


if __name__ == "__main__":
    init_db()
    app.run(host="127.0.0.1", port=5000, debug=False)
