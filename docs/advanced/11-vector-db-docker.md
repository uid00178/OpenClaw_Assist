# Шаг 8: Векторная память с эмбеддингами + Docker

> **Время на воркшопе**: 20 минут (самый технический шаг)
> **Цель**: участник разворачивает векторную БД и подключает её к OpenClaw

---

## Что такое векторная память и почему это суперсила

### Проблема keyword-поиска

Допустим, 2 месяца назад вы обсуждали:
> *«Тут какая-то фигня с авторизацией в session-store, race condition какой-то»*

А сегодня хотите найти:
> *«Где мы обсуждали тот баг с параллельными запросами?»*

С keyword-поиском вы **не найдёте** — слова разные. С векторным — найдёте мгновенно.

### Как работают эмбеддинги

```
"Тут какая-то фигня с авторизацией" 
        ↓
[embedding model]
        ↓
[0.12, -0.45, 0.78, ..., 0.33]  ← 1536 чисел
        ↓
  хранится в векторной БД
```

```
"Тот баг с параллельными запросами"
        ↓
[embedding model]
        ↓
[0.15, -0.42, 0.81, ..., 0.29]  ← 1536 чисел
        ↓
  cosine similarity с предыдущим = 0.94 → match!
```

**Главная суперсила**: ищет **по смыслу**, а не по словам.

---

## Что проговариваем в начале

> *«Это тот самый момент когда ваш ассистент получит суперсилу. Векторный поиск — это то, что отличает ассистента от калькулятора. Помните Google? Так вот, это Google для ВАШЕГО ассистента. Только локально, бесплатно, и знает всё что вы когда-либо ему говорили.»*
>
> *«Через 30 минут ваш ассистент будет находить обсуждения по смыслу. Не по словам. По смыслу. Это та самая суперсила, которая превращает хорошего ассистента в невероятного.»*

---

## Архитектура

```
┌─────────────────────────────────────────────────────────┐
│  OpenClaw agent                                          │
│     │                                                    │
│     ├─→ Embedding provider (minimax/MiniMax-M3)          │
│     │   Конвертирует текст в 1536-мерный вектор           │
│     │                                                    │
│     └─→ Vector DB (Qdrant / Chroma / pgvector)           │
│         Хранит векторы, ищет по cosine similarity        │
│                                                          │
│  Плагин memory-core в OpenClaw сводит это вместе        │
└─────────────────────────────────────────────────────────┘
```

---

## Варианты Vector DB

| БД | Плюсы | Минусы | Когда выбирать |
|---|---|---|---|
| **Qdrant** | Быстрый, легко деплоится, REST API | Требует Docker | Production, ≥10k сообщений |
| **Chroma** | Минимальный setup, embed в Python | Менее масштабируемо | Хобби, <10k сообщений |
| **pgvector** | Вместе с Postgres, ACID | Нужен Postgres | Уже есть Postgres в стеке |
| **In-memory (FAISS)** | Без Docker, быстро | Теряется при рестарте | Эксперимент, не прод |

**Для воркшопа выбираем Qdrant + Docker**:
- Один docker-compose файл
- Production-ready
- REST API (можно curl'ить)

---

## 🚀 Установка Qdrant через Docker на Ubuntu

> **Предусловие**: Docker установлен (`docker --version`).

### Шаг 8.1: создаём директорию для данных

```bash
mkdir -p ~/qdrant-data
cd ~/qdrant-data
```

### Шаг 8.2: docker-compose.yml

```bash
cat > docker-compose.yml << 'EOF'
version: "3.8"

services:
  qdrant:
    image: qdrant/qdrant:latest
    container_name: qdrant
    restart: unless-stopped
    ports:
      - "6333:6333"   # REST API
      - "6334:6334"   # gRPC (опционально)
    volumes:
      - ./data:/qdrant/storage
    environment:
      - QDRANT__SERVICE__GRPC_PORT=6334
      - QDRANT__TELEMETRY_DISABLED=true
    # На воркшопе можно без auth, в проде обязательно
    # command: ["--api-key", "your-secret-key"]
EOF
```

### Шаг 8.3: запуск

```bash
docker compose up -d
```

**Ожидаемый ответ**:
```
[+] Running 2/2
 ✔ Network qdrant-data_default  Created
 ✔ Container qdrant              Started
```

### Шаг 8.4: проверка

```bash
# Статус
docker ps | grep qdrant

# Health-check
curl http://localhost:6333/health
```

**Ожидаемый ответ**:
```json
{"title":"qdrant - vector search engine","version":"1.12.0","status":"ok"}
```

Если видите `"status":"ok"` — Qdrant живой.

> 💡 *Web UI доступен на http://localhost:6333/dashboard*

---

## 🔌 Подключаем Qdrant к OpenClaw

### Шаг 8.5: включаем vector memory в конфиге

```bash
openclaw config set plugins.memory-core.vector.enabled true
openclaw config set plugins.memory-core.vector.provider qdrant
openclaw config set plugins.memory-core.vector.endpoint http://localhost:6333
openclaw config set plugins.memory-core.vector.collection openclaw-memory
openclaw config set plugins.memory-core.vector.dimension 1536
```

### Шаг 8.6: включаем embedding provider

```bash
openclaw config set plugins.memory-core.embeddings.enabled true
openclaw config set plugins.memory-core.embeddings.model minimax/MiniMax-M3
# или более дешёвая модель для эмбеддингов:
# openclaw config set plugins.memory-core.embeddings.model minimax/MiniMax-embed-1
```

> 💡 *MiniMax-M3 имеет встроенную поддержку эмбеддингов 1536-dim. Если используете другого провайдера моделей, подберите эмбеддинги соответственно (OpenAI text-embedding-3 = 1536, Voyage = 1024, etc.).*

### Шаг 8.7: рестартуем Gateway

```bash
openclaw gateway restart
openclaw memory status --deep
```

**Ожидаемый ответ**:
```
Memory index: ready
Vector store: qdrant @ http://localhost:6333
Collection: openclaw-memory (0 vectors)
Embeddings: minimax/MiniMax-M3 (1536-dim)
```

---

## 📥 Заполняем векторную память

### Шаг 8.8: бэкфилл существующих сообщений

Если у вас уже есть `memory/*.md` файлы — перенесём их в Qdrant:

```bash
openclaw memory index --rebuild --include-vector
```

**Что произойдёт**:
- Все файлы из `memory/` прочитаются
- Каждый будет преобразован в эмбеддинг
- Векторы загрузятся в Qdrant

Длительность: 1-5 минут в зависимости от объёма.

### Шаг 8.9: проверка

```bash
# Сколько векторов в коллекции?
curl http://localhost:6333/collections/openclaw-memory
```

**Ожидаемый ответ** (пример):
```json
{
  "result": {
    "status": "green",
    "optimizer_status": "ok",
    "vectors_count": 145,
    "points_count": 145,
    "segments_count": 4,
    "config": null
  },
  "status": "ok",
  "time": 0.001
}
```

---

## 🔍 Тестируем семантический поиск

### Через CLI

```bash
openclaw memory search "что мы обсуждали про авторизацию"
```

**Ожидаемый ответ**:
```
Found 3 results:

1. [score: 0.92] 2026-04-15.md
   "обсуждали race condition в session-store..."

2. [score: 0.87] 2026-04-22.md  
   "PR для нового oauth-провайдера, ждём ревью..."

3. [score: 0.79] 2026-05-03.md
   "security-команда одобрила миграцию..."
```

### Через Telegram

```
Ты: — Найди обсуждение про авторизацию
```

**Ассистент**:
- Преобразует ваш вопрос в эмбеддинг
- Найдёт top-5 ближайших в Qdrant
- Выдаст summary с цитатами

---

## 📊 Что даёт векторная память в проде

| Задача | Без векторов | С векторами |
|---|---|---|
| Найти обсуждение про X | grep по памяти | семантический поиск |
| «Где мы обсуждали X?» | нужно помнить слова | работает на любых формулировках |
| Связать новую задачу с прошлыми | руками | автоматически |
| Ответить на старый вопрос | не помнит | найдёт контекст |
| Onboard нового разраба в проект | долго | 5 минут |

**Главная суперсила**: агент **помнит не только факты, но и связи между фактами**.

---

## 🛠️ Troubleshooting

### Qdrant не стартует

```bash
docker logs qdrant
# Смотрим ошибку

# Частая причина: порт занят
lsof -i :6333
```

### OpenClaw не видит Qdrant

```bash
# Проверь endpoint
openclaw config get plugins.memory-core.vector.endpoint
# Должно быть http://localhost:6333

# Проверь что Qdrant слушает
curl http://localhost:6333/health
```

### `embeddings: provider not configured`

```bash
openclaw config set plugins.memory-core.embeddings.enabled true
openclaw config set plugins.memory-core.embeddings.model minimax/MiniMax-M3
openclaw gateway restart
```

### Медленный первый поиск

Первый запрос после индексации может быть медленным (Qdrant индексирует). Через минуту — быстро.

### Забыли создать collection

Qdrant создаст автоматически при первой записи. Если нет:

```bash
curl -X PUT http://localhost:6333/collections/openclaw-memory \
  -H "Content-Type: application/json" \
  -d '{"vectors": {"size": 1536, "distance": "Cosine"}}'
```

---

## Альтернатива: Chroma (если нет Docker)

```bash
pip install chromadb

# Запуск в Python-процессе
python3 -c "
import chromadb
client = chromadb.PersistentClient(path='./chroma-data')
collection = client.create_collection('openclaw-memory')
print('Chroma ready')
"
```

В OpenClaw:

```bash
openclaw config set plugins.memory-core.vector.provider chroma
openclaw config set plugins.memory-core.vector.endpoint ./chroma-data
```

---

## 🎯 Live-demo на воркшопе

**Перед шагом**:
1. Участники пишут боту 3-5 сообщений на разные темы (проект, проблема, идея)
2. Ждут 30 секунд (memory пишется)

**Во время шага**:
1. Поднимают Qdrant (5 минут)
2. Подключают к OpenClaw (5 минут)
3. Делают `memory index --rebuild`
4. Тестируют семантический поиск через Telegram

**Wow-момент**: попросите найти что-то по формулировке, которой **никогда не было** в сообщениях. Ассистент найдёт.

> *«Вы нашли обсуждение по смыслу, а не по словам. Вот это — та самая суперсила ассистента.»*

---

## Что проговариваем в конце

> *«Векторная память — это ваш личный Google, который знает всё что вы когда-либо обсуждали. Через год использования вы будете спрашивать «помнишь, мы обсуждали X два месяца назад?» — и получать ответ. Это и есть персональный ассистент.»*

---

## Чеклист «шаг 8 пройден»

- [ ] Qdrant запущен в Docker (`docker ps | grep qdrant`)
- [ ] `curl localhost:6333/health` возвращает ok
- [ ] `openclaw memory status --deep` показывает vector store
- [ ] `openclaw memory search` работает семантически
- [ ] Понимаете разницу между keyword и semantic поиском

---

## Что дальше

[`09-skills-workshop.md`](./09-skills-workshop.md) — скилы и Skill Workshop. Суперспособности ассистента.