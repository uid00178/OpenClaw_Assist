# Что участник забирает с воркшопа

> **Раздаточный материал**: чеклисты, команды, шаблоны, Docker Compose, идеи.

---

## 🎯 Главное, что нужно запомнить

```
У вас есть персональный ассистент.
Ваш контекст. Ваши скилы. Ваша память. Ваше время.

OpenClaw = firstLocal + open source + Skill Workshop.
Данные ваши, код открытый, скилы свои.
```

---

## 📋 Чеклист «мой ассистент работает»

### Установка и Telegram (шаги 1-2)
- [ ] `openclaw --version` показывает 2026.7+
- [ ] Gateway работает (`openclaw gateway status`)
- [ ] Workspace `~/my-assistant` создан
- [ ] Агент `my-assistant` зарегистрирован
- [ ] Telegram-бот подключён через `openclaw channels add`

### Мастер-установка (шаг 3)
- [ ] `bash scripts/master-setup.sh` отработал без ошибок
- [ ] В `~/my-assistant/` появились AGENTS.md, SOUL.md, USER.md, MEMORY.md
- [ ] В `.commands/` появились morning.md, context.md, standup.md
- [ ] В `skills/` появились 5 базовых скилов
- [ ] `openclaw cron list` показывает 4 job'а (dreaming, morning, weekly-memory, vector-rebuild)

### Персонализация (шаг 4)
- [ ] USER.md заполнен (5 секций)
- [ ] SOUL.md подстроен под ваш стиль
- [ ] Команда `/context` в Telegram показывает ваши данные

### Векторный поиск (шаг 5)
- [ ] Qdrant запущен в Docker (если есть)
- [ ] `openclaw memory search` находит по смыслу
- [ ] Поиск через Telegram работает

### Свой скил (шаг 6)
- [ ] Создан минимум 1 свой скил
- [ ] Skill Workshop используется
- [ ] Список из 5+ идей для будущих скилов

---

## 📚 Шпаргалка команд

### Базовые
```bash
openclaw --version                # версия
openclaw status                    # общий статус
openclaw gateway start|stop        # управление Gateway
openclaw agents list               # мои агенты
```

### Каналы
```bash
openclaw channels list                  # каналы
openclaw channels add telegram --token ***  # добавить
openclaw channels logs --tail 50        # логи
```

### Модели
```bash
openclaw models list                                    # каталог
openclaw infer model run --model minimax/MiniMax-M3 \
  --prompt "Reply: OK"
openclaw config set agents.defaults.model.primary X    # сменить
```

### Память
```bash
openclaw memory status                  # статус индекса
openclaw memory search "X"              # поиск
openclaw memory add --content "X"       # добавить
openclaw memory promote --top 5         # продвинуть в MEMORY.md
openclaw memory index --rebuild         # переиндексировать
```

### Скилы
```bash
openclaw skills list               # все скилы
openclaw skills install X          # установить
openclaw skills check              # что готово
```

### Cron
```bash
openclaw cron list                 # все джобы
openclaw cron run NAME --force     # запустить сейчас
openclaw cron runs NAME            # история
```

### Skill Workshop
```bash
openclaw skill-workshop list
openclaw skill-workshop create --name X --description Y
openclaw skill-workshop apply PROPOSAL_ID
```

---

## 🗂️ Шаблоны файлов

### SOUL.md
```markdown
# SOUL.md - Who Am I?

- **Name**: [имя агента]
- **Vibe**: [как общается]
- **Tone**: [тон]
- **Default emoji**: [эмодзи]

## Чего НЕ делаю
- [3-5 пунктов]
```

### USER.md
```markdown
# USER.md

## Basics
- **Name**: [имя]
- **Role**: [роль]
- **Timezone**: [tz]

## Communication
- [стиль]

## What matters
- [3-5 вещей]

## What to avoid
- [3-5 вещей]

## Current projects
- [1-3 проекта]
```

### MEMORY.md (заполняется автоматически)
```markdown
# Long-Term Memory

## Curated facts
- (через `openclaw memory promote`)

## Recent decisions
- (по мере использования)
```

### SKILL.md
```markdown
---
name: my-skill
description: Когда использовать (агент читает для routing)
emoji: 🎯
model: minimax/MiniMax-M3
---

# Skill Name

Что делает скил.

## Используй когда
- [триггеры]

## Что делать
- [шаги]

## Не делай
- [антипаттерны]

## Формат ответа
```
[пример]
```
```

---

## 🐳 Docker Compose для Qdrant

`~/qdrant-data/docker-compose.yml`:

```yaml
version: "3.8"

services:
  qdrant:
    image: qdrant/qdrant:latest
    container_name: qdrant
    restart: unless-stopped
    ports:
      - "6333:6333"
      - "6334:6334"
    volumes:
      - ./data:/qdrant/storage
    environment:
      - QDRANT__TELEMETRY_DISABLED=true
```

Команды:

```bash
cd ~/qdrant-data
docker compose up -d
curl localhost:6333/health
```

---

## 💡 10 идей что отдать ассистенту завтра

1. **Утренняя сводка** (cron 9:00): тикеты + PR + календарь
2. **Stand-up draft** (cron 9:30 каждый день): что делал / буду / блокеры
3. **PR summary** (скил): что в PR #N за 30 секунд
4. **Jira quick** (скил): сводка по тикету в 3 строки
5. **Поиск по памяти** (векторный): «где мы обсуждали X?»
6. **Dreaming** (cron 3:00): инсайты за день
7. **Release checklist** (скил): что проверить перед релизом
8. **Onboarding buddy** (скил): ответы на вопросы нового разраба
9. **Weekly digest** (cron пятница 17:00): что произошло за неделю
10. **Slack context** (скил): что обсуждали в канале за день

---

## 🔗 Полезные ссылки

- [OpenClaw docs](https://docs.openclaw.ai)
- [OpenClaw GitHub](https://github.com/openclaw/openclaw)
- [ClawHub](https://clawhub.ai) — каталог скилов
- [Skill Workshop](https://docs.openclaw.ai/skills)
- [Vector memory plugin](https://docs.openclaw.ai/memory)

---

## 📞 Что делать если что-то сломалось

1. **Не паникуйте**. 80% проблем — перезагрузка.
2. `openclaw gateway restart`
3. `openclaw status` — посмотреть что красное
4. `openclaw channels logs --tail 100` — логи
5. [Discord OpenClaw](https://discord.gg/openclaw) — спросить
6. [GitHub Issues](https://github.com/openclaw/openclaw/issues) — баг

---

## 🎓 Что дальше после воркшопа

### Завтра
- Поговорите с ассистентом 10 раз. Привыкните к стилю.

### Через неделю
- Напишите 2-3 своих скила под свои задачи
- Обновите USER.md на основе реального опыта

### Через месяц
- У вас будет 5-10 скилов
- Dreaming присылает инсайты каждое утро
- Вы не представляете как жили без этого

### Через 3 месяца
- Расшарьте 2-3 скила с командой
- Onboard нового коллеги через ассистента

---

## 🕶️ Финальные слова

> **Вы прошли воркшоп. У вас есть ассистент. Это ваш.**
>
> **Ваш workspace, ваши скилы, ваша память, ваше время.**
>
> **Пользуйтесь. И не забывайте обновлять USER.md 🙂**