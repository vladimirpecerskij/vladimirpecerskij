# Привет, я Владимир Печерский 👋

**Network & Systems Engineer | Python & Kotlin Developer**

Специализируюсь на автоматизации сетевой инфраструктуры, проектировании распределённых высоконагруженных систем, прикладных AI/LLM-инструментах и нативной разработке под Android.

---

## Инженерные проекты и лаборатории на GitHub

### 1. [ai-for-network-engineers](https://github.com) — AI-автоматизация и безопасный NetOps
- **Стек:** Python, Ollama (Local LLM), Pydantic, Jinja2, TextFSM / NTC-Templates, MCP SDK v2, Containerlab, Batfish, Docker, GitHub Actions.
- **О проекте:** локальный контур диагностики и аудита сетевых конфигураций (Cisco IOS / Junos), парсинг CLI-выводов, защита от галлюцинаций и утечек секретов (`ConfigRedactor`), собственный MCP-сервер для живых маршрутизаторов, статический анализ (`Batfish`) и блокирующий CI/CD-пайплайн.

### 2. [system_design](https://github.com) — Проектирование высоконагруженных систем
- **Стек:** System Design, OpenAPI 3.0, DBML, Mermaid, Cassandra, PostgreSQL, Redis, Kafka, S3/CDN.
- **О проекте:**
  - **Мессенджер (WhatsApp, 200M DAU):** 6 итераций архитектуры от расчёта RPS/Storage до Polyglot Persistence (`Cassandra LSM` + `Sharded PostgreSQL` + `Redis`), кворумной и полусинхронной репликации, `Transactional Outbox` и паттернов отказоустойчивости (`Circuit Breaker`, `Graceful Degradation`).
  - **Социальная сеть (ВКонтакте, 50M DAU):** спецификация REST API (OpenAPI 3.0), ER-модель БД (DBML) с шардированием (`4096 VBuckets` + `Debezium CDC`) и расчёт дисков на 5 лет.

### 3. [software-engineering-fullstack-course](https://github.com) — Фундаментальная программная инженерия
- **Стек:** Python, FastAPI, Docker, Locust, GitHub Actions, Алгоритмы, Сети Петри, TOGAF / TCO.
- **О проекте:** сквозной курс из 8 модулей — от 16-битного АЛУ на вентилях `NAND` и ассемблера Hack до оптимизированного `Union-Find`, верификации параллельных процессов на Сетях Петри, защитного программирования, `Token Bucket Rate Limiter`, расчёта 3-летнего `TCO`, `Self-Attention` и контейнеризованного `FastAPI`-сервиса с нагрузочным тестом `Locust`.

### 4. [5-weekend-ai-projects-python](https://github.com) — Прикладные AI-приложения на Python
- **Стек:** Python, Streamlit, Ollama, SpeechRecognition, gTTS, pypdf, TF-IDF, Pillow.
- **О проекте:** 5 готовых веб-приложений с UI на Streamlit — голосовой AI-ассистент (`ASR -> LLM -> TTS`), локальный RAG чат-бот по PDF/TXT документам, генератор изображений по тексту, анализатор/описатель изображений и Map-Reduce `TL;DR`-суммаризатор длинных текстов.

### 5. [myfirs_android-app](https://github.com) — Нативная Android-разработка (Kotlin)
- **Стек:** Kotlin, AndroidX / Jetpack (`ViewModel`, `LiveData`, `Room`, `WorkManager`), `Retrofit`, `Gson`, `JUnit 4`, Gradle, GitHub Actions.
- **О проекте:** 7 практических модулей по нативной разработке под Android — жизненный цикл `Activity` и `Fragment`, `RecyclerView` с `DiffUtil`, база данных `Room` с миграциями, многопоточность и фоновые задачи `WorkManager`, `FileProvider` и масштабирование `Bitmap`, сетевой клиент `Retrofit`, кастомный `View` с обработкой жестов и модульные тесты `JUnit 4`.
