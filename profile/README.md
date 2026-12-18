# Little Hackathons

[Русская версия](#русская-версия)


We build games for hackathons and tools for learning and everyday productivity. Our projects include a browser game about telecom engineering, an offline personal planner for Windows and Android, and a Telegram bot for exam practice.


## Beyond the Tower

A story-driven 2D game about a student trying out telecom engineering. Over three days of an internship, players restore mobile calls, locate a fiber-optic break, and relieve network congestion.

**[Play in your browser](https://little-hackathons.github.io/telecom-intern-release-beta/)** · [Source code](https://github.com/Little-hackathons/telecom-intern-release-beta) · [Presentation (PDF, Russian)](https://github.com/Little-hackathons/telecom-intern-release-beta/blob/HEAD/presentation/za-predelami-vyshki.pdf)

### Screenshots

| Main menu | Family dinner |
| :---: | :---: |
| ![Main menu](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/screenshots/menu.jpg) | ![Family dinner](https://raw.githubusercontent.com/Little-hackathons/.github/main/profile/assets/beyond-dining-room.webp) |
| **Career guidance center** | **Engineer’s workstation** |
| ![Career guidance center](https://raw.githubusercontent.com/Little-hackathons/.github/main/profile/assets/beyond-hall.webp) | ![Engineer’s workstation](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/src/assets/case-02/workplace.webp) |
| **Telecom office** | **Internship finale** |
| ![Telecom office](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/src/assets/case-05/office.webp) | ![Internship finale](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/screenshots/ending.jpg) |

<details>
<summary>Contributions and tech stack</summary>

### Contributions

- [Matvey](https://github.com/DatskiDa) and [Maxim](https://github.com/pycckuu225) developed the game and wrote the code together.
- [nogcoJlHyx](https://github.com/nogcoJlHyx) wrote the story and documented the game concept and all its mechanics.

TypeScript · React · Zustand · Vite

</details>

---

## Minder

An offline-first personal planner for Windows and Android that brings daily focus, quick capture, checklists, the Eisenhower matrix, and Kanban boards into one local app—no accounts or cloud required.

**[Download v1.2.0 (Windows & Android)](https://github.com/Little-hackathons/Minder/releases/tag/v1.2.0)** · [Source code](https://github.com/Little-hackathons/Minder) · [Original by VasinAlexander](https://github.com/VasinAlexander/Minder)

### Screenshots

| Home (Windows) | Inbox (Windows) |
| :---: | :---: |
| ![Home on Windows](https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/desktop-home.png) | ![Inbox on Windows](https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/desktop-inbox.png) |
| **Nine Things 1-3-5 (Windows)** | **Eisenhower Matrix (Windows)** |
| ![Nine Things on Windows](https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/desktop-nine.png) | ![Eisenhower Matrix on Windows](https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/desktop-matrix.png) |

| Home (Android) | Matrix (Android) | Kanban (Android) |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/mobile-home.png" width="220" alt="Home on Android"> | <img src="https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/mobile-matrix.png" width="220" alt="Matrix on Android"> | <img src="https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/mobile-kanban.png" width="220" alt="Kanban on Android"> |

<details>
<summary>Contributions and tech stack</summary>

### Contributions

- [Sasha](https://github.com/VasinAlexander) created the original Minder for Android (architecture, design system, 1-3-5 daily plan, lists, Eisenhower matrix, and Kanban).
- [Matvey](https://github.com/DatskiDa) built the Windows desktop version, Inbox with global quick capture (`Ctrl+Shift+M`), desktop/mobile UI redesign, and the 1.2.0 release.

Flutter · Dart · Riverpod · go_router · Isar

</details>

---

## Telegram Exam Trainer

A Telegram bot that lets students practice with an exam question bank and review mistakes in the same chat.

[Original by nogcoJlHyx](https://github.com/nogcoJlHyx/Local-LLM-Telegram-Bot-xam-preparation) · [Python fork by DatskiDa](https://github.com/Little-hackathons/Local-LLM-Telegram-Bot-xam-preparation) · [Rust port by DatskiDa](https://github.com/Little-hackathons/Local-LLM-Telegram-Bot-xam-preparation-rust)

<a href="https://raw.githubusercontent.com/nogcoJlHyx/Local-LLM-Telegram-Bot-xam-preparation/HEAD/assets/demo.png"><img src="https://raw.githubusercontent.com/nogcoJlHyx/Local-LLM-Telegram-Bot-xam-preparation/HEAD/assets/demo.png" alt="Telegram chat showing an exam question, an incorrect answer, and the bot’s explanation" width="480"></a>

<details>
<summary>How the bot works</summary>

1. Start a session with `/exam` and answer each question in chat.
2. The bot checks multiple-choice and simple numeric answers against rules. It uses a local language model through Ollama to assess written answers against the question’s criteria.
3. After each answer, the bot shows the result, a model answer, and an explanation. At the end, it shows the session score.

The Python fork and Rust port save progress in SQLite. Use `/resume` to continue a session, `/mistakes` to revisit missed questions, or `/retry` to resubmit a saved answer if the checker was unavailable. The Rust port can use the Python version’s question bank and progress database.

### Demo in Telegram

The screenshot shows the start of a session, the first question, and the bot’s explanation after an incorrect answer.

</details>

---


## Team


[@DatskiDa](https://github.com/DatskiDa) · [@nogcoJlHyx](https://github.com/nogcoJlHyx) · [@pycckuu225](https://github.com/pycckuu225) · [@VasinAlexander](https://github.com/VasinAlexander)

## Русская версия

<details>
<summary>Открыть профиль на русском</summary>

# Little Hackathons


Делаем игры для хакатонов и полезные инструменты для учёбы и повседневных задач. Среди наших проектов — браузерная игра о работе инженера связи, офлайн-планировщик для Windows и Android и Telegram-бот для подготовки к экзаменам.


## За пределами вышки

Сюжетная 2D-игра о школьнике, который пробует себя в роли инженера связи. За три дня стажировки игрок восстанавливает мобильные звонки, ищет обрыв оптоволокна и разгружает перегруженный канал.

**[Играть в браузере](https://little-hackathons.github.io/telecom-intern-release-beta/)** · [Исходный код](https://github.com/Little-hackathons/telecom-intern-release-beta) · [Презентация PDF](https://github.com/Little-hackathons/telecom-intern-release-beta/blob/HEAD/presentation/za-predelami-vyshki.pdf)

### Кадры из игры

| Главное меню | Семейный ужин |
| :---: | :---: |
| ![Главное меню](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/screenshots/menu.jpg) | ![Семейный ужин](https://raw.githubusercontent.com/Little-hackathons/.github/main/profile/assets/beyond-dining-room.webp) |
| **Центр профориентации** | **Рабочее место инженера** |
| ![Центр профориентации](https://raw.githubusercontent.com/Little-hackathons/.github/main/profile/assets/beyond-hall.webp) | ![Рабочее место инженера](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/src/assets/case-02/workplace.webp) |
| **Офис связи** | **Финал стажировки** |
| ![Офис связи](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/src/assets/case-05/office.webp) | ![Финал стажировки](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/screenshots/ending.jpg) |

<details>
<summary>Вклад участников и стек</summary>

### Кто что сделал

- [Матвей](https://github.com/DatskiDa) и [Максим](https://github.com/pycckuu225) вместе разрабатывали игру и писали код.
- [nogcoJlHyx](https://github.com/nogcoJlHyx) написал сценарий и описал концепцию игры и все её механики.

TypeScript · React · Zustand · Vite

</details>

---

## Minder

Личный офлайн-планировщик для Windows и Android: быстрая запись во «Входящие», план дня «Девять дел» (1-3-5), списки с таймингами, матрица Эйзенхауэра и канбан-доски в одном приложении — без аккаунтов и интернета.

**[Скачать v1.2.0 (Windows и Android)](https://github.com/Little-hackathons/Minder/releases/tag/v1.2.0)** · [Исходный код](https://github.com/Little-hackathons/Minder) · [Оригинал от VasinAlexander](https://github.com/VasinAlexander/Minder)

### Скриншоты

| Главная (Windows) | Входящие (Windows) |
| :---: | :---: |
| ![Главная на Windows](https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/desktop-home.png) | ![Входящие на Windows](https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/desktop-inbox.png) |
| **Девять дел 1-3-5 (Windows)** | **Матрица Эйзенхауэра (Windows)** |
| ![Девять дел на Windows](https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/desktop-nine.png) | ![Матрица на Windows](https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/desktop-matrix.png) |

| Главная (Android) | Матрица (Android) | Канбан (Android) |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/mobile-home.png" width="220" alt="Главная на Android"> | <img src="https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/mobile-matrix.png" width="220" alt="Матрица на Android"> | <img src="https://raw.githubusercontent.com/Little-hackathons/Minder/main/screenshots/mobile-kanban.png" width="220" alt="Канбан на Android"> |

<details>
<summary>Вклад участников и стек</summary>

### Кто что сделал

- [Саша](https://github.com/VasinAlexander) создал исходный Minder для Android (архитектура, дизайн-система, «Девять дел», списки, матрица Эйзенхауэра и канбан).
- [Матвей](https://github.com/DatskiDa) сделал версию для Windows, раздел «Входящие» с глобальной быстрой записью (`Ctrl+Shift+M`), редизайн интерфейса и релиз 1.2.0.

Flutter · Dart · Riverpod · go_router · Isar

</details>

---

## Telegram-тренажёр для подготовки к экзаменам

Бот помогает тренироваться на экзаменационных вопросах и разбирать ошибки прямо в Telegram.

[Оригинал от nogcoJlHyx](https://github.com/nogcoJlHyx/Local-LLM-Telegram-Bot-xam-preparation) · [Форк на Python от DatskiDa](https://github.com/Little-hackathons/Local-LLM-Telegram-Bot-xam-preparation) · [Порт на Rust от DatskiDa](https://github.com/Little-hackathons/Local-LLM-Telegram-Bot-xam-preparation-rust)

<a href="https://raw.githubusercontent.com/nogcoJlHyx/Local-LLM-Telegram-Bot-xam-preparation/HEAD/assets/demo.png"><img src="https://raw.githubusercontent.com/nogcoJlHyx/Local-LLM-Telegram-Bot-xam-preparation/HEAD/assets/demo.png" alt="Диалог в Telegram с экзаменационным вопросом, неверным ответом и пояснением бота" width="480"></a>

<details>
<summary>Как работает бот</summary>

1. Запускаешь тренировку командой `/exam` и отвечаешь на вопросы сообщениями в чате.
2. Бот проверяет варианты ответа и простые числовые ответы по правилам. Развёрнутые ответы оценивает по критериям задания с помощью локальной языковой модели в Ollama.
3. После каждого ответа бот показывает результат, эталон и пояснение. В конце тренировки подводит итог.

В Python-форке и Rust-порте прогресс хранится в SQLite. Команда `/resume` продолжает тренировку, `/mistakes` помогает повторить вопросы с ошибками, а `/retry` повторно отправляет сохранённый ответ на проверку после сбоя. Rust-порт может использовать банк вопросов и базу прогресса из Python-версии.

### Как выглядит диалог

На скриншоте видно начало тренировки, первый вопрос и пояснение бота после неверного ответа.

</details>

---


## Команда


[@DatskiDa](https://github.com/DatskiDa) · [@nogcoJlHyx](https://github.com/nogcoJlHyx) · [@pycckuu225](https://github.com/pycckuu225) · [@VasinAlexander](https://github.com/VasinAlexander)

</details>
