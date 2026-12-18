# Little Hackathons

[Русская версия](#русская-версия)


We build games for hackathons and tools for learning. Our projects include a browser game about telecom engineering and a Telegram bot for exam practice.


## Beyond the Tower

A story-driven 2D game about a student trying out telecom engineering. Over three days of an internship, players restore mobile calls, locate a fiber-optic break, and relieve network congestion.

**[Play in your browser](https://little-hackathons.github.io/telecom-intern-release-beta/)** · [Source code](https://github.com/Little-hackathons/telecom-intern-release-beta) · [Presentation (PDF, Russian)](https://github.com/Little-hackathons/telecom-intern-release-beta/blob/HEAD/presentation/za-predelami-vyshki.pdf)

### Screenshots

| Main menu | Family dinner |
| :---: | :---: |
| ![Main menu](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/screenshots/menu.jpg) | ![Family dinner](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/src/assets/dining-room.webp) |
| **Career guidance center** | **Engineer’s workstation** |
| ![Career guidance center](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/src/assets/center/hall.webp) | ![Engineer’s workstation](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/src/assets/case-02/workplace.webp) |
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

## Telegram Exam Trainer

A Telegram bot that lets students practice with an exam question bank and review mistakes in the same chat.

[Original by nogcoJlHyx](https://github.com/nogcoJlHyx/Local-LLM-Telegram-Bot-xam-preparation) · [Python fork by DatskiDa](https://github.com/DatskiDa/Local-LLM-Telegram-Bot-xam-preparation) · [Rust port by DatskiDa](https://github.com/DatskiDa/Local-LLM-Telegram-Bot-xam-preparation-rust)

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


[@DatskiDa](https://github.com/DatskiDa) · [@nogcoJlHyx](https://github.com/nogcoJlHyx) · [@pycckuu225](https://github.com/pycckuu225) · [Sasha](https://github.com/VasinAlexander)

## Русская версия

<details>
<summary>Открыть профиль на русском</summary>

# Little Hackathons


Делаем игры для хакатонов и инструменты для учёбы. Среди наших проектов — браузерная игра о работе инженера связи и Telegram-бот для подготовки к экзаменам.


## За пределами вышки

Сюжетная 2D-игра о школьнике, который пробует себя в роли инженера связи. За три дня стажировки игрок восстанавливает мобильные звонки, ищет обрыв оптоволокна и разгружает перегруженный канал.

**[Играть в браузере](https://little-hackathons.github.io/telecom-intern-release-beta/)** · [Исходный код](https://github.com/Little-hackathons/telecom-intern-release-beta) · [Презентация PDF](https://github.com/Little-hackathons/telecom-intern-release-beta/blob/HEAD/presentation/za-predelami-vyshki.pdf)

### Кадры из игры

| Главное меню | Семейный ужин |
| :---: | :---: |
| ![Главное меню](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/screenshots/menu.jpg) | ![Семейный ужин](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/src/assets/dining-room.webp) |
| **Центр профориентации** | **Рабочее место инженера** |
| ![Центр профориентации](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/src/assets/center/hall.webp) | ![Рабочее место инженера](https://raw.githubusercontent.com/Little-hackathons/telecom-intern-release-beta/main/src/assets/case-02/workplace.webp) |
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

## Telegram-тренажёр для подготовки к экзаменам

Бот помогает тренироваться на экзаменационных вопросах и разбирать ошибки прямо в Telegram.

[Оригинал от nogcoJlHyx](https://github.com/nogcoJlHyx/Local-LLM-Telegram-Bot-xam-preparation) · [Форк на Python от DatskiDa](https://github.com/DatskiDa/Local-LLM-Telegram-Bot-xam-preparation) · [Порт на Rust от DatskiDa](https://github.com/DatskiDa/Local-LLM-Telegram-Bot-xam-preparation-rust)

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


[@DatskiDa](https://github.com/DatskiDa) · [@nogcoJlHyx](https://github.com/nogcoJlHyx) · [@pycckuu225](https://github.com/pycckuu225) · [Саша](https://github.com/VasinAlexander)

</details>
