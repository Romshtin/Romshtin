# Привет, я Роман 👋

**Тестирую и автоматизирую задачи с помощью ИИ.**
&nbsp;

## 🔧 Бэкграунд

- **QA Engineer**

  Ручное и исследовательское тестирование, аналитика качества

- **Automation QA**

  Selenium, API-тесты, CI/CD пайплайны, Postman, Python

- **Developer**

  Автоматизация на Python, скрипты, внутренние инструменты

- **AI Automator**

  LLM, агентные сценарии, RAG-системы, MCP
&nbsp;

## 🛠️ Стек

- **AI / LLM**

  Ollama, LangChain, FAISS, SentenceTransformers, MCP

- **Backend**

  Python, FastAPI, aiogram, SQLite, pydantic

- **QA / Автоматизация**

  Selenium, pytest, Postman, Git, CI/CD

- **Векторные базы**

  LanceDB, semantic search, embeddings
&nbsp;

## 🚀 Что делаю сейчас

- **Автоматизация с ИИ**

  Решаю задачи: от создания сайтов под конкретные нужды до разработки AI-чатботов с памятью и пониманием контекста

## 🧾 Проект: пайплайн разбора обращений

**Письмо клиента страховой: тип, поля, документы и данные полиса — и решение, отправить ответ или передать человеку**

- **Тип и поля**

  Модель определяет тип обращения — заявление о выплате, статус, вопрос по полису, жалоба — и извлекает поля по отдельной Pydantic-схеме для каждого типа

- **База знаний**

  11 документов с правилами и проверками: нарезка по разделам, эмбеддинги `bge-m3`, FAISS; в промпт уходят top-3 фрагмента с указанием файла и раздела

- **Данные клиента**

  Полис, клиент и заявления достаются из SQLite кодом, а не моделью: по номеру полиса или по email отправителя

- **Ответ и эскалация**

  Черновик ответа по фактам и цитатам: в SQLite и отдельным файлом `replies/` с причиной проверки. Бизнес-правила отдают человеку: низкая уверенность, нет полиса, ущерб выше лимита, жалоба, не указана дата события

- **Проверка качества**

  Golden set из 18 писем (тип, полис, доп. поля, решение), pytest без модели, локальный трейсинг шагов и токенов вместо LangSmith

**Стек:** Python, LangChain (LCEL), Ollama, FAISS, SQLite, pydantic, Docker, GitHub Actions → [inbox-pipeline](https://github.com/Romshtin/inbox-pipeline)
&nbsp;

## 📚 База знаний

**Хранит заметки и находит нужную информацию по смыслу, а не только по точному слову**

- **Локальное хранение**

  Заметки и исходники книг хранятся локально; авторские материалы исключены из Git через `.gitignore`

- **Векторный индекс**

  LanceDB + SentenceTransformers (`all-MiniLM-L6-v2`) для семантического поиска по заметкам

- **MCP-сервер**

  Интеграция с Claude Code через Model Context Protocol: добавляй `.md`-файлы — они проиндексируются автоматически

- **Безопасность**

  Никакие секреты, IP-адреса, токены или персональные данные не хранятся в репозитории

**Стек:** LanceDB, SentenceTransformers, MCP → [knowledge_base](https://github.com/Romshtin/knowledge_base)
&nbsp;

## 🔍 Поиск людей под задачи в Telegram/VK

**Сбор и фильтрация публичных постов и комментариев по заданным критериям**

- **Два источника**

  Telegram (Telethon + SOCKS5-мост) и VK (API с user/service токенами)

- **Маркерная фильтрация**

  Взвешенные маркеры и минимальный score — остаются только релевантные записи

- **PowerShell-скилл**

  Запуск из Claude Code одной командой: `/find_ppl` — подъём моста, сбор, фильтрация, гашение моста

- **Этичные ограничения**

  Только публичные данные, без спама, без автоматизации авторизации, без хранения секретов в репе

**Стек:** Telethon, python-socks, requests, PKCE VK ID SDK, PowerShell 5.1 → [find_ppl](https://github.com/Romshtin/find_ppl)
&nbsp;

## 📫 Контакты

[![VK](https://img.shields.io/static/v1?style=for-the-badge&logo=vk&message=vk&label=&color=4C75A3&labelColor=000000)](https://vk.com/id1048836436)
[![Telegram](https://img.shields.io/static/v1?style=for-the-badge&logo=telegram&message=telegram&label=&color=4165a3&labelColor=000000)](https://t.me/Romshtin)
[![Email](https://img.shields.io/static/v1?style=for-the-badge&logo=gmail&message=gmail&label=&color=e8203b&labelColor=000000)](mailto:roman.kirillov.qa@gmail.com)
