# RAG Demo — PGVector + OpenAI Embeddings + Claude

Практичний приклад RAG pipeline для лекції 2.5.

## Що потрібно

- Docker (для PGVector)
- Python 3.10+
- OpenAI API ключ (для embeddings)
- Anthropic API ключ (для Claude)

## Запуск

```bash
# 1. Піднімаємо PGVector
docker compose up -d

# 2. Встановлюємо залежності
pip install -r requirements.txt

# 3. Задаємо API ключі
export OPENAI_API_KEY=sk-...
export ANTHROPIC_API_KEY=sk-ant-...

# 4. Запускаємо pipeline
python rag_pipeline.py
```

## Що робить скрипт

1. Підключається до PGVector і створює таблицю з vector extension
2. Завантажує `knowledge-base.md` і розбиває на чанки
3. Створює embeddings через OpenAI `text-embedding-3-small`
4. Зберігає чанки + embeddings в PGVector
5. Шукає релевантні чанки за запитом (semantic search)
6. Передає знайдений контекст Claude для генерації відповіді

## Зупинка

```bash
docker compose down
# Видалити дані: docker compose down -v
```
