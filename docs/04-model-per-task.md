# Шаг 4: Модель под задачу — скилы, сабмодели, рой (5 мин)

> **Цель шага**: понять главную мысль воркшопа — **модель под задачу**. Три уровня настройки:
> 1. **Per-skill** — модель в YAML frontmatter скила
> 2. **Subagent** — подагент со своей моделью, ролью и контекстом
> 3. **Рой** — несколько агентов, каждый со своей специализацией и моделью
>
> К концу шага — у вас есть заготовка роя: основной агент + один специализированный под ваш проект.

> **Сквозная идея шага**: «Не выбирайте модель раз и навсегда. Пусть OpenClaw выбирает модель под каждую задачу. Дорогое — для важного, дешёвое — для рутины, сильное — для анализа. А вы только описываете, чего хотите.»

---

## Что проговариваем в начале

> *«Главная мысль этого шага — и воркшопа — простая: модель — под задачу. Не один раз выбрать и забыть, а динамически: рутина — дешёвая, анализ — сильная, текст — топовая, картинки — мультимодальная. OpenClaw умеет это из коробки.*
>
> *И у нас три уровня как это настроить: от простого (per-skill) до продвинутого (рой из агентов). Разберём все три.»*

---

## Уровень 1: Per-skill модель (1 минута)

> *«Самый простой уровень. В YAML frontmatter скила указываете модель. OpenClaw при вызове скила использует её.»*

```markdown
---
name: jira-quick
description: Сводка по Jira-тикету в 3 строки
emoji: 🎫
model: minimax/MiniMax-M2.7       # дешёвая — тут не нужен reasoning
fallback:
  - minimax/MiniMax-M3           # если M2.7 упала
---
```

Per-skill настройка — это уже знакомо. Разберём уровни выше.

---

## Уровень 2: Subagent — подагент со своей моделью (2 минуты)

> *«Subagent — это как скил, но у него своя личность, своя модель и часто свой контекст. Используйте когда скил стал слишком сложным.»*

### Создаём subagent

```bash
openclaw agents add code-reviewer \
  --workspace ~/my-assistant/agents/code-reviewer \
  --model minimax/MiniMax-M3 \
  --bind "skill:code-review"
```

### Что внутри

```
~/my-assistant/agents/
└── code-reviewer/
    ├── AGENTS.md              ← system prompt для этого агента
    ├── USER.md                ← опционально: свой контекст
    ├── SOUL.md                ← свой голос
    └── SKILL.md               ← скилы этого подагента
```

### Когда использовать subagent вместо скила

| Скил | Subagent |
|---|---|
| Один вызов, один результат | Многошаговый процесс |
| Та же личность ассистента | Своя личность и голос |
| Одна модель | Своя модель + fallback |
| Без отдельного контекста | Может иметь свой USER.md / MEMORY.md |

Пример: subagent `code-reviewer` который:
- Имеет модель M3 (нужен reasoning)
- Имеет свой `SOUL.md` где написано «я сварливый ревьюер, говорю прямо»
- Использует свой набор скилов

---

## Уровень 3: Рой агентов (2 минуты)

> *«Рой — это несколько subagent'ов, каждый со своей ролью. OpenClaw роутит задачи между ними.»*

### Зачем рой

- **Разные модели под разные задачи**: рутина → M2.7, анализ → M3, текст → Opus
- **Изоляция контекстов**: dreaming-agent не видит код-ревью
- **Параллелизм**: несколько агентов работают одновременно
- **Failover**: один упал — другой подхватил

### Пример роя для воркшопа

```bash
# Основной ассистент (уже есть из Шага 1-3)
openclaw agents list
# - my-assistant (M3, default)

# Добавляем code-reviewer
openclaw agents add code-reviewer \
  --workspace ~/my-assistant/agents/code-reviewer \
  --model minimax/MiniMax-M3 \
  --bind "skill:code-review,skill:pr-review"

# Добавляем jira-quick (дешёвая модель для рутины)
openclaw agents add jira-quick \
  --workspace ~/my-assistant/agents/jira-quick \
  --model minimax/MiniMax-M2.7 \
  --bind "skill:jira-quick"

# Добавляем dreamer (сильный reasoning для ночной рефлексии)
openclaw agents add dreamer \
  --workspace ~/my-assistant/agents/dreamer \
  --model deepseek/deepseek-v4-pro \
  --bind "cron:dreaming-cycle"
```

### Как OpenClaw роутит

```
Задача: «Сводка по тикету JIRA-123»
  ↓
По description скила → jira-quick agent (M2.7)
  ↓
Ответ через 5 секунд, $0.001

Задача: «Проверь мой PR»
  ↓
По description скила → code-reviewer agent (M3)
  ↓
Ответ через 30 секунд, $0.05
```

---

## Динамические модели (новый уровень)

> *«Вместо фиксированной модели в скиле можно указать `model: auto`. OpenClaw выберет модель сам по типу задачи.»*

```markdown
---
name: smart-route
description: Выбрать модель под тип задачи (текст / код / анализ / изображение)
model: auto
---

Когда пользователь даёт задачу:
1. Определи тип: текст / код / анализ / изображение
2. Для текста → Opus 4.6 (топ)
3. Для кода → M3 + DeepSeek fallback
4. Для анализа → DeepSeek V4
5. Для рутины → M2.7
```

OpenClaw автоматически выбирает модель на основе:
- Типа задачи (классификация по prompt)
- Размера контекста
- Вашего бюджета (если настроен лимит)
- Доступности провайдера

---

## Какие модели для каких задач

| Задача | Модель | Почему |
|---|---|---|
| Парсинг, форматирование | **M2.7** | Дёшево, быстро, не нужен reasoning |
| Общение с пользователем | **M3** | Default, большой контекст, мультимодальность |
| Code review | **M3** + DeepSeek fallback | Нужен reasoning |
| Dreaming (ночная рефлексия) | **DeepSeek V4** | Сильный reasoning, open weights |
| Сложный текст | **Opus 4.6** | Топовое качество |
| Изображения / PDF | **M3** | Нативная мультимодальность |
| Большой код-проект в контексте | **M3** (1M токенов) | Огромный контекст |

---

## 🎙 Что проговариваем ведущему

> *«Запомните: модель — это не бог, а инструмент. И в OpenClaw этот инструмент — динамический. Вы не выбираете один раз. Вы настраиваете три уровня: per-skill, subagent, рой — и OpenClaw сам выбирает подходящую модель для каждой задачи.*
>
> *Это то, что в SaaS-мире невозможно в принципе. Там одна модель на всё. У вас — рой под ваши задачи.»*

---

## 5 шаблонов подагентов под типичные роли

### 1. Code reviewer (M3)
```bash
openclaw agents add code-reviewer \
  --workspace ~/my-assistant/agents/code-reviewer \
  --model minimax/MiniMax-M3 \
  --bind "skill:code-review,skill:pr-review"
```

### 2. Jira quick (M2.7 — дёшево)
```bash
openclaw agents add jira-quick \
  --workspace ~/my-assistant/agents/jira-quick \
  --model minimax/MiniMax-M2.7 \
  --bind "skill:jira-quick"
```

### 3. Dreamer (DeepSeek V4 — сильный reasoning)
```bash
openclaw agents add dreamer \
  --workspace ~/my-assistant/agents/dreamer \
  --model deepseek/deepseek-v4-pro \
  --bind "cron:dreaming-cycle"
```

### 4. Writer (Opus 4.6 — топ для текста)
```bash
openclaw agents add writer \
  --workspace ~/my-assistant/agents/writer \
  --model anthropic/claude-opus-4-6 \
  --bind "skill:blog-post,skill:doc-update"
```

### 5. Vision analyst (M3 — мультимодальность)
```bash
openclaw agents add vision \
  --workspace ~/my-assistant/agents/vision \
  --model minimax/MiniMax-M3 \
  --bind "skill:describe-image,skill:pdf-summarize"
```

---

## Чеклист «шаг 4 пройден»

- [ ] Понимаете три уровня: per-skill, subagent, рой
- [ ] У вашего основного скила указан `model` и `fallback`
- [ ] Добавили минимум 1 subagent со своей моделью
- [ ] Понимаете что такое `model: auto` (динамический выбор)
- [ ] Знаете какая модель для какой задачи

---

## 🚨 Troubleshooting

### Subagent не запускается
- Проверьте что `--workspace` указывает на новую папку
- `openclaw agents list` должен показать нового агента
- Перезапустите Gateway

### Роутинг не работает
- Проверьте `--bind` — там должен быть скил, к которому этот агент привязан
- `openclaw agents show code-reviewer` — посмотрите bindings

### Модель не отвечает
- `openclaw infer model run --model minimax/MiniMax-M3 --prompt "OK"` — health-check
- Проверьте fallback-цепочку — есть ли альтернатива
- Если все упали — посмотрите `openclaw logs`

---

## Дальше

[`05-what-next.md`](./05-what-next.md) — что делать дальше, чтобы ассистент рос вместе с вами.

## 📚 Углублённое чтение

- [`advanced/16-models-selection.md`](./advanced/16-models-selection.md) — выбор моделей подробно
- [`advanced/12-skills-workshop-deep.md`](./advanced/12-skills-workshop-deep.md) — скилы глубоко
- `openclaw agents --help` — все команды для агентов
- `openclaw models --help` — все команды для моделей