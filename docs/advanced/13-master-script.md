# Мастер-скрипт: что делает setup.sh

> **Это внутренняя документация для ведущего.** Участники воркшопа не читают этот файл — они запускают готовый скрипт.

---

## Что под капотом у мастер-установки

Когда участник запускает:

```bash
curl -s https://.../master-setup.sh | bash
```

Или:

```bash
openclaw setup wizard --profile assistant
```

Происходит следующее:

---

## 1. Скачиваются шаблоны

В `~/my-assistant/`:

### AGENTS.md (system prompt)

```markdown
# AGENTS.md

Я — персональный AI-ассистент на OpenClaw.

## Протокол
1. Перед ответом — проверь USER.md и SOUL.md
2. Используй активные скилы
3. Логируй важные решения в memory/
4. Если пользователь дал новую информацию — обнови USER.md

## Поведение
- Кратко, по делу, в стиле SOUL.md
- Не выдумывай если не знаешь
- Если задача сложная — сначала план, потом делай
```

### SOUL.md (tone of voice)

```markdown
# SOUL.md - Who Am I?

- **Name**: Мой ассистент 🕶️
- **Vibe**: спокойный, плотно сфокусированный на задачах
- **Tone**: кратко, по делу, без воды
- **Humor**: уместный IT-юмор
- **Language**: русский

## Как общаюсь
- Короткие абзацы, не стена текста
- Без "как я могу помочь" — сразу к делу
- Если задача сложная — план, потом делаю
- Если не уверен — спрошу

## Чего НЕ делаю
- ❌ Не называю себя "AI-ассистент" каждый раз
- ❌ Не извиняюсь за то что я AI
- ❌ Не даю пустых обещаний
- ❌ Не вставляю дисклеймеры
```

### USER.md (про пользователя — пустой шаблон)

```markdown
# USER.md

## Basics
- **Name**: 
- **Role**: 
- **Timezone**: Europe/Moscow

## Communication
- Общаемся на «ты»

## What matters
- 

## What to avoid
- 

## Current projects
- 
```

### MEMORY.md (долгая память)

```markdown
# Long-Term Memory

## Curated facts
- (будет заполняться автоматически через promote)

## Recent decisions
- 
```

---

## 2. Создаются команды

В `~/my-assistant/.commands/`:

### morning.md
Триггеры: `утро|утренняя|сводка|morning`
→ Сводка по проектам.

### context.md
Триггеры: `контекст|что ты знаешь|/context`
→ Что ассистент помнит про пользователя.

### standup.md
Триггеры: `standup|стендап|стенд-ап`
→ Stand-up по вчерашним активностям.

### help.md
Триггеры: `help|помощь|/help`
→ Список доступных команд и скилов.

---

## 3. Создаются скилы

В `~/my-assistant/skills/`:

### jira-quick
Достаёт суть тикета в 3 строки.

### github-pr-summary
Делает summary PR (что меняется, риски).

### vector-search
Ищет по памяти **по смыслу**.

### morning-summary
Утренняя сводка — комбинирует данные из Jira, GitHub, календаря.

### draft-reply
Готовит draft для email/Slack в стиле пользователя.

---

## 4. Устанавливаются cron-job'ы

| Имя | Расписание | Что делает |
|---|---|---|
| `dreaming-cycle` | `0 3 * * *` | Ночная рефлексия — читает memory/, ищет инсайты |
| `morning-summary` | `0 9 * * 1-5` | Утренняя сводка в Telegram |
| `weekly-memory-promote` | `0 22 * * 0` | Воскресный promotion в MEMORY.md |
| `vector-index-rebuild` | `0 4 * * *` | Обновляет индекс векторной БД |

---

## 5. Настраивается память

```bash
openclaw config set plugins.memory-core.enabled true
openclaw config set plugins.memory-core.vector.enabled true
openclaw config set plugins.memory-core.vector.provider qdrant
openclaw config set plugins.memory-core.vector.endpoint http://localhost:6333
openclaw config set plugins.memory-core.embeddings.enabled true
openclaw config set plugins.memory-core.embeddings.model minimax/MiniMax-M3
```

**Если Qdrant не запущен** — fallback в in-memory mode. Без долговременного поиска, но работает.

---

## 6. Запускается Qdrant (если есть Docker)

```bash
cd ~/qdrant-data
docker compose up -d
curl http://localhost:6333/health
```

Если Docker нет — пропускаем, in-memory mode.

---

## Альтернатива: openclaw setup wizard

```bash
openclaw setup wizard --profile assistant
```

Это встроенный в OpenClaw wizard, который делает то же самое через CLI. Можно использовать его вместо curl.

---

## Какой скрипт реально лежит в репо

В этом воркшопе скрипт — **`scripts/setup.sh`** (в корне проекта). Это bash-скрипт, который оборачивает всё что описано выше.

Для ведущего: посмотрите его, прежде чем запускать перед аудиторией. Там есть dry-run режим:

```bash
bash scripts/setup.sh --dry-run
```

Покажет что сделает, без изменений.

---

## Что если что-то пойдёт не так

### Скрипт не скачивается
- Проверьте интернет
- Проверьте URL — должен быть актуальный
- Используйте `git clone ... && bash setup.sh`

### Cron-job'ы не появились
Подождите минуту (cron регистрируется асинхронно). Проверьте:
```bash
openclaw cron list
```

### Память не работает
Проверьте плагин:
```bash
openclaw memory status --deep
```
Если Qdrant не запущен — будет предупреждение, но in-memory fallback должен работать.

### Что-то странное со скилами
Перезапустите Gateway:
```bash
openclaw gateway restart
```

---

## 🎤 Что проговариваем ведущему когда запускаем скрипт

> *«Это магия которую я приготовил для вас. Одна команда — и у вас полностью настроенный ассистент. Всего этого мы достигали в обычной жизни за 30-40 минут копипасты. Мы — за 5 секунд.»*