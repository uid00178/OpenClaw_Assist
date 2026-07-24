# Шаг 3: Advance — мастер-установка и активная память (5 мин)

> **Цель шага**: за 5 минут у вас полностью настроенный ассистент — память, dreaming, утренняя сводка, векторный поиск, 5 готовых скилов, embeddings через локальный Ollama. Вы ничего не пишете — мастер-скрипт делает всё. Тут же проверяем что vector-поиск работает.

---

## Что такое vector storage

В OpenClaw 2026.7+ memory-core хранит embeddings **локально** в sqlite-vec — это расширение SQLite для векторного поиска. Таблица `memory_index_chunks_vec` живёт прямо в `openclaw-agent.sqlite` вашего агента.

**Никаких внешних векторных БД не нужно** — ни Qdrant, ни Weaviate, ни Pinecone. Всё в одном файле.

```
~/dev/project/my-assistant/  (workspace)
~/.openclaw/agents/my-assistant/agent/openclaw-agent.sqlite  (memory + embeddings)
~/.config/ollama/.../nomic-embed-text/  (embedding-модель)
```

Размерность — **768** (модель `nomic-embed-text`).

---

## Что произойдёт

Когда вы запустите мастер-скрипт, в вашем workspace появится:

```
my-assistant/
├── AGENTS.md              ← system prompt
├── SOUL.md                ← tone of voice
├── USER.md                ← про вас (заполните в шаге 4)
├── MEMORY.md              ← долгая память
├── .commands/
│   ├── morning.md         ← команда /morning
│   ├── context.md         ← команда /context
│   └── standup.md         ← команда /standup
├── skills/
│   ├── jira-quick/        ← тикеты
│   ├── github-pr-summary/ ← PR review
│   ├── vector-search/     ← поиск по памяти
│   ├── morning-summary/   ← утренняя сводка
│   └── draft-reply/       ← draft для Slack/email
└── memory/                ← для daily-логов
```

И в OpenClaw появятся:
- **4 cron-job'а**:
  - 🌙 `dreaming-cycle` — каждую ночь в 3:00
  - 🌅 `morning-summary` — каждый будний день в 9:00
  - 📅 `weekly-memory-promote` — воскресенье в 22:00
  - 🔍 `vector-index-rebuild` — ежедневно в 4:00
- **Embeddings через локальный Ollama** (`nomic-embed-text`)
- **Active-memory плагин** включён — автоинжект релевантной памяти в каждый ответ

---

## 🚀 Одна команда

```bash
curl -s https://raw.githubusercontent.com/.../master-setup.sh | bash
```

Или если скрипт уже скачан:

```bash
bash master-setup.sh --workspace=$HOME/my-assistant --agent=my-assistant
```

### Параметры

| Флаг | Что делает |
|---|---|
| `--workspace=DIR` | Где создать workspace (default `~/my-assistant`) |
| `--agent=NAME` | Имя агента в OpenClaw (default `my-assistant`) |
| `--no-embeddings` | Пропустить Ollama embeddings (память будет работать только через FTS) |
| `--dry-run` | Только показать что будет сделано, ничего не менять |

**Что произойдёт за 2-3 минуты**:
1. Скачаются шаблоны USER.md, SOUL.md, MEMORY.md, AGENTS.md
2. Установятся 5 базовых скилов + 3 inline-команды
3. Создадутся 4 cron-job'а (с идемпотентностью — можно перезапускать без дублей)
4. Скопируются auth-профили от main-агента (чтобы CLI работал)
5. Скачается `nomic-embed-text` в Ollama (274 MB)
6. Создастся alias `text-embedding-3-small` → `nomic-embed-text`
7. OpenAI provider в OpenClaw перенаправится на Ollama (`http://localhost:11434/v1`)
8. Включится плагин `active-memory`
9. Gateway перезапустится

---

## Требования

- **OpenClaw** ≥ 2026.7
- **Ollama** — для embeddings. Установка: `curl -fsSL https://ollama.com/install.sh | sh`

Без Ollama скрипт всё равно отработает — память просто не будет работать через vector search (используется FTS — обычный текстовый поиск по словам).

---

## ✅ Проверка (1 минута)

```bash
# Проверяем workspace
ls ~/my-assistant/

# Проверяем cron
openclaw cron list --agent my-assistant

# Проверяем скилы
ls ~/my-assistant/skills/

# Проверяем что embeddings работают
echo "тест памяти" > ~/my-assistant/memory/test.md
openclaw memory index --agent my-assistant
openclaw memory search "тест" --agent my-assistant
```

**Ожидаемый ответ**:
```
AGENTS.md  MEMORY.md  SOUL.md  USER.md  memory/  skills/  crons/
```
Memory search должен вернуть вашу запись с score > 0.

### Где хранятся embeddings

```bash
sqlite3 ~/.openclaw/agents/my-assistant/agent/openclaw-agent.sqlite \
  "SELECT model, dimension, COUNT(*) FROM memory_embedding_cache GROUP BY model, dimension"
```

Ожидаемо:
```
text-embedding-3-small|768|<N>
```

(`text-embedding-3-small` — это alias на nomic-embed-text; физически Ollama отдаёт 768-мерные векторы.)

---

## 📱 Тест в Telegram (1 минута)

Напишите боту (токен от @BotFather):

```
— Что ты умеешь?
```

Ожидаемый ответ:
```
🕶️ Я — твой ассистент.

Я умею:
• /morning — утренняя сводка
• /standup — твой stand-up
• /context — что я про тебя знаю
• Jira-тикеты, GitHub PR, поиск по памяти — всё через меня

Напиши мне что-нибудь — я подстроюсь под тебя.
```

---

## 🎙 Что проговариваем ведущему

> *«Это мастер-установка. За одну команду. Я сделал так чтобы вы не набивали 30 команд вручную. Это и есть сила OpenClaw — агенты помогают настраивать агентов.»*
>
> *«Сейчас у вас:*
> — *память с embeddings через Ollama (без OpenAI ключа!),*
> — *векторное хранилище в sqlite-vec локально — никакого внешнего Qdrant не нужно,*
> — *4 cron-job'а (включая dreaming и утреннюю сводку),*
> — *5 готовых скилов + 3 команды,*
> — *active-memory — автоинжект релевантных воспоминаний в каждый ответ.»*
>
> *«Это то, что вручную настраивалось бы 30-40 минут. Мы сделали за 5.»*

---

## Чеклист «шаг 3 пройден»

- [ ] Мастер-скрипт запущен
- [ ] Все файлы в workspace появились
- [ ] `openclaw cron list` показывает 4 job'а
- [ ] `openclaw memory search` возвращает результаты
- [ ] Бот в Telegram подтверждает что умеет

---

## 🚨 Troubleshooting

### `curl: command not found`
```bash
sudo apt install curl
```

### Ollama не установлена
Скрипт предупредит и пропустит embeddings — память будет работать через FTS (текстовый поиск по словам, без векторов).
Установите Ollama потом:
```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama serve &
ollama pull nomic-embed-text
ollama cp nomic-embed-text text-embedding-3-small
```
И вручную добавьте в `~/.openclaw/openclaw.json`:
```json
"models": { "providers": { "openai": {
  "baseUrl": "http://localhost:11434/v1",
  "apiKey": "***"
}}}
```

### Мастер-скрипт не скачивается
- Проверьте интернет
- Спросите у ведущего — у него есть альтернативный способ (Git, локальная копия)

### Cron-jobs не появились
Подождите 60 секунд и проверьте снова. Если всё ещё пусто — спросите ведущего.

### Memory search не работает (ошибка "text-embedding-3-small not found")
```bash
# Проверьте что Ollama работает и alias создан
ollama list
# Должен быть text-embedding-3-small:latest
```
Если нет — выполните шаги из секции "Ollama не установлена".

### Бот не видит скилы
Перезапустите Gateway:
```bash
openclaw gateway restart
```

---

## Дальше

Возвращаемся к Шагу 2 ([`02-telegram.md`](./02-telegram.md)) если ещё не подключили Telegram, иначе сразу переходим к Шагу 4 — [`04-model-per-task.md`](./04-model-per-task.md) (Модель под задачу).

---

## Бонус: проверяем vector search (2 минуты, после Шага 4)

> *Это опциональная проверка. Если время поджимает — пропускаем. Воркшоп и без этого работает.*

### Как это работает

Когда вы пишете ассистенту «найди то что мы обсуждали про авторизацию»:

1. Ваш вопрос превращается в **эмбеддинг** — вектор из 768 чисел (через локальный Ollama, модель `nomic-embed-text`)
2. Этот вектор сравнивается со всеми **векторами** в вашей памяти (таблица `memory_index_chunks_vec` в `openclaw-agent.sqlite` через расширение **sqlite-vec**)
3. Находятся **самые близкие по смыслу**, не по словам

Это ваш личный Google — только локально и про **ваши** разговоры. Никаких внешних сервисов не нужно.

### Тест 1: Найди по смыслу (1 минута)

В Telegram напишите боту:
```
— О чём мы вчера спорили в команде про новый флоу авторизации?
```

**Ожидаемый ответ**:
```
🕶️ Нашёл:

Вчера в #auth-team обсуждали:
— миграцию на session-store (race condition)
— что Петя предложил делать через Redis
— возражения Саши про TTL ключей

Ключевая договорённость: сначала TTL 30 сек, потом 5 мин.
```

### Тест 2: Поиск через CLI (1 минута)

```bash
openclaw memory search "что обсуждали про авторизацию"
```

**Ожидаемый ответ**:
```
Found 3 results (semantic):

1. [score 0.94] 2026-07-21.md
   "обсуждали миграцию auth, Петя предложил..."

2. [score 0.87] 2026-07-19.md
   "race condition в session-store..."

3. [score 0.79] 2026-07-15.md
   "секьюрити-команда одобрила..."
```

Обратите внимание на **score** — это cosine similarity. Чем выше, тем ближе по смыслу.

### Тест 3: Загадайте слово (1 минута)

В Telegram:
```
— Найди обсуждение про "тот баг" (любая тема)
```

Ассистент найдёт обсуждение, в котором баг упоминался — **даже если вы его описали другими словами**.

### Почему это суперсила

| Обычный поиск | Векторный поиск |
|---|---|
| Ищет по ключевым словам | Ищет по смыслу |
| «race condition» найдёт только это | «тот странный баг» — тоже найдёт |
| Не понимает контекст | Учитывает контекст |
| Забывает через час | Помнит всё |

### 🎙 Что проговариваем ведущему

> *«Поздравляю — у вас теперь не просто ассистент. У вас ассистент с Google для ВАШЕЙ памяти. Через год вы будете писать ему: «помнишь, мы обсуждали X два месяца назад?» — и получать ответ. Это и есть персональный ассистент.»*

### Troubleshooting

#### Поиск возвращает пустоту
- Возможно, ещё нет данных в памяти (только что настроили)
- Напишите боту 5-10 сообщений на разные темы → подождите 30 секунд
- Повторите поиск

#### Score низкий
Просто значит, что по смыслу это не очень близко. Попробуйте другую формулировку.

#### Ollama не установлена / не запущена
Без Ollama векторный поиск не работает — будет только FTS (по словам). Чтобы включить:
```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama serve &
ollama pull nomic-embed-text
ollama cp nomic-embed-text text-embedding-3-small
openclaw memory index --agent my-assistant --force
```

Подробности: [`advanced/11-vector-db-docker.md`](./advanced/11-vector-db-docker.md)
