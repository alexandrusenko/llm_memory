Проект: Система темпоральной Wiki-памяти для AI-агента
Это система, которая автоматически превращает деловую переписку и документы в структурированную базу знаний (Wiki) с поддержкой RAG-поиска.
Что она делает
1. 
Инжест — сканирует папку .sources/, хеширует файлы, перемещает их в vault/sources/
2. 
Парсинг и чанкинг — разбивает документы на сообщения, затем на чанки (скользящее окно)
3. 
Извлечение фактов — LLM извлекает атомарные утверждения из чанков
4. 
Кластеризация — сопоставляет факты со статьями через векторный поиск
5. 
Редактирование статей — LLM обновляет или создаёт Wiki-статьи (JSON)
6. 
Сохранение и индексация — сохраняет обновлённые статьи и индексирует их в векторной БД
7. 
Поиск и ответы — семантический поиск по статьям + генерация ответа
Как использовать
1. Установка зависимостей
pip install openai numpy chromadb watchdog pydantic pyyaml
2. Настройка
Создайте файл config.yaml в корне проекта со следующими секциями:

```yaml
# Temporal Wiki-Memory System Configuration
# Model: unsloth/Qwen3.6-27B на локальном сервере

directories:
  sources: ".sources"
  vault_sources: "vault/sources"
  vault_articles: "vault/articles"

ingest:
  poll_interval_seconds: 10
  allowed_extensions:
    - ".txt"
    - ".md"
    - ".eml"

chunking:
  window_size: 4000
  overlap: 200

embedding:
  provider: "openai"
  model: "text-embedding-3-small"
  dimensions: 1536

clustering:
  similarity_threshold: 0.75
  min_concepts_for_article: 2
  orphan_handling: "store"

article_editor:
  llm_model: "unsloth/Qwen3.6-27B"
  temperature: 0.1
  max_tokens: 1500

cross_links:
  top_k: 5
  link_similarity_threshold: 0.65

static_links:
  enabled: true
  links: []

retrieval:
  search_top_k: 5
  acceptance_threshold: 0.7
  include_crosslinks_in_context: true
  max_history_entries: 2
```

Установите API-ключ для эмбеддингов:
set OPENAI_API_KEY=sk-...

**Локальная LLM (OpenAI-совместимый сервер):**
Система использует `unsloth/Qwen3.6-27B` через OpenAI-совместимый эндпоинт. Задайте переменную окружения:
set LLM_BASE_URL=http://localhost:8001/v1

Либо укажите `base_url` в секции `article_editor` config.yaml:
```yaml
article_editor:
  llm_model: "unsloth/Qwen3.6-27B"
  base_url: "http://localhost:8001/v1"
  temperature: 0.1
  max_tokens: 1500
```

Для других OpenAI-совместимых серверов (Ollama, LM Studio, llama.cpp) измените `LLM_BASE_URL` соответственно:
- Ollama: `http://localhost:11434/v1`
- LM Studio: `http://localhost:1234/v1`
- llama.cpp server: `http://localhost:8080/v1`
3. Запуск
Инжест новых документов:
python -m src.main ingest
python -m src.main ingest --sources ./my-docs
Полный пайплайн обработки (парсинг → чанкинг → извлечение → кластеризация → редактор → сохранение → индексация):
python -m src.main pipeline document.txt message.eml
python -m src.main pipeline --directory ./my-docs
Запрос к базе знаний:
python -m src.main query "Какое решение по энергоснабжению?"
4. Структура данных
.scripts/          ← сюда кладёте новые документы (.txt, .md, .eml)
vault/
  sources/         ← архив обработанных документов
  articles/        ← JSON-статьи Wiki
Архитектура (модули в src/)

| Модуль | Назначение |
|--------|------------|
| ingest/ | Загрузка файлов, файловый ватчер |
| parser/ | Парсинг .txt, .md, .eml |
| chunker/ | Скользящее окно для чанкинга |
| extractor/ | LLM-извлечение фактов |
| clustering/ | Векторная кластеризация |
| editor/ | LLM-редактор статей, перекрёстные ссылки |
| vector_store/ | ChromaDB для векторного поиска |
| pipeline/ | Оркестратор полного цикла: Parse → Chunk → Extract → Cluster → Edit → Save → Index |
| query/ | Поиск, контекст, генерация ответов |
| storage/ | Хранение статей, загрузка по ID |
| db/ | SQLite метаданные |
| llm/ | Клиент LLM (OpenAI API + локальные Ollama/LM Studio/llama.cpp) |
| embedding/ | Клиент эмбеддингов |
| queue/ | Асинхронная очередь задач |
Тесты
98 тестов, все проходят. Покрытие включает юнит-тесты, интеграционные тесты, сценарные тесты и тесты обработки ошибок.

Запуск всех тестов:
pytest tests/

Запуск с покрытием:
pytest tests/ --cov=src --cov-report=term-missing

Структура тестов:

| Файл | Тестов | Что тестирует |
|------|--------|---------------|
| test_ingest.py | 13 | Хеширование SHA-256, перемещение в vault, обнаружение дубликатов |
| test_chunker.py | 21 | Разбиение на чанки, скользящее окно с перекрытием, граничные случаи (пустые сообщения, нулевой/отрицательный размер окна) |
| test_extractor.py | 16 | Извлечение концептов через LLM, валидация модели Concept (типы, entities, supersedes, source date) |
| test_integration.py | 29 | Полный пайплайн инжест → статья, обновление истории, перекрёстные ссылки, алиасы, краевые случаи |
| test_scenarios.py | 8 | Импрецизные запросы (синонимы), пустые данные, порог релевантности, алиасы, контекст с историей и cross-links |
| test_errors.py | 11 | Retry-логика LLM (3 попытки, exponential backoff), парсинг JSON, деградация при отказе векторного хранилища, кластеризация при ошибке эмбеддинга |

Фикстуры (conftest.py):
- `mock_config` — мок конфигурации с тестовыми параметрами (chunking, clustering, retrieval)
- `patch_config` — автоматическое подменяет `get_config` во всех тестах (autouse)

Исправленные баги:
- `extractor/fact_extractor.py`: исключение `generate_json` теперь пробрасывается наверх; ошибки парсинга возвращают пустой список
- `llm/client.py`: исправлена проверка mock-поля в тестах