# Шаг 9: Скилы и Skill Workshop

> **Время на воркшопе**: 10 минут
> **Цель**: участник понимает как делать свои скилы и использует Skill Workshop

---

## Что такое скил

**Скил** = мини-плагин для ассистента. Это папка с `SKILL.md` (промпт + метаданные) и опциональными скриптами.

```
skills/
├── jira-quick/
│   ├── SKILL.md           # промпт + описание
│   └── helper.py          # опциональный код
├── github-pr-summary/
│   ├── SKILL.md
│   └── pr_summary.py
└── morning-briefing/
    └── SKILL.md
```

**Когда ассистент видит запрос, он сам выбирает подходящий скил.** Это называется **tool routing**.

---

## Что проговариваем в начале

> *«Скилы — это то, что делает вашего ассистента ВАШИМ. Через них он учится делать то, что нужно вам в работе, а не то, что решил продакт-менеджер. В обычном мире фичу ждёшь месяцами. У вас скил пишется за 5 минут. Не нужен PR в чужой репо, не нужен апрув. Создал папку, написал SKILL.md — готово. Это как App Store, только у себя.»*

---

## Встроенные скилы OpenClaw

```bash
openclaw skills list
```

**Ожидаемый ответ** (пример):
```
Available skills:
- weather              (current weather + forecasts)
- notion               (Notion CLI/API integration)
- video-frames         (extract frames from video)
- meme-maker           (search meme templates)
- diagram-maker        (create SVG/Excalidraw diagrams)
- skill-creator        (create/edit/tidy AgentSkills)
- skill-workshop       (curate/revise skill workshop proposals)
- taskflow             (coordinate multi-step detached tasks)
- taskflow-inbox-triage (example inbox triage pattern)
- python-debugpy       (debug Python with pdb/debugpy)
- node-inspect-debugger (debug Node.js with node inspect)
- healthcheck          (audit/harden OpenClaw hosts)
- node-connect         (diagnose node pairing issues)
- browser-automation   (control web pages via browser tool)
- canvas               (present HTML on canvases)
- spike                (run throwaway prototypes)
- clawhub              (search/install skills from ClawHub)
```

### Установка скила из ClawHub

```bash
# Поиск
openclaw skills search "github"

# Установка
openclaw skills install clawhub:github-pr-summary
```

После установки скил сразу доступен агенту. Не нужен рестарт.

---

## Анатомия SKILL.md

Минимальный скил:

```markdown
---
name: jira-quick
description: Fetch Jira issue summary, status, and linked tickets.
emoji: 🎫
model: minimax/MiniMax-M2.7
---

# Jira Quick

Быстро достать суть тикета: статус, assignee, linked tickets, последние комменты.

## Используй когда

- Пользователь спрашивает про тикет (JIRA-XXX, PROJ-N)
- Нужно узнать статус задачи
- Нужно свести несколько тикетов в одно summary

## Что делать

1. Извлеки ID тикета из сообщения (формат: XXX-NNN)
2. Используй `openclaw channels` или скрипт `scripts/jira.py`
3. Верни: title, status, assignee, linked tickets, top-3 comments

## Не делай

- Не ходи в Jira без явной просьбы (только когда нужен конкретный тикет)
- Не открывай больше 5 тикетов за раз
- Не присылай полный JSON — только human-readable summary

## Формат ответа

```
🎫 **PROJ-123** — Название тикета
Статус: In Progress | Assignee: Стас
Linked: PROJ-124, PROJ-125
Last comment: ...
```
```

**Ключевые поля frontmatter**:

| Поле | Зачем |
|---|---|
| `name` | Уникальный ID скила |
| `description` | Когда использовать (агент читает это для routing) |
| `emoji` | Иконка в UI |
| `model` | Какую модель использовать (экономия!) |

---

## 🎯 Live: создаём свой первый скил за 5 минут

### Скил «github-pr-summary»

```bash
mkdir -p ~/assistant-workspace/skills/github-pr-summary
cd ~/assistant-workspace/skills/github-pr-summary

cat > SKILL.md << 'EOF'
---
name: github-pr-summary
description: Summarize GitHub pull requests — what changed, why, risks.
emoji: 🔍
model: minimax/MiniMax-M3
---

# GitHub PR Summary

Сделать краткое summary PR: что меняется, зачем, какие риски.

## Используй когда

- Пользователь даёт ссылку на PR или номер
- "Что в этом PR?", "расскажи про PR #1234"
- Нужно понять стоит ли ревьюить

## Что делать

1. Возьми URL или номер PR
2. Если есть доступ — посмотри через `gh pr view`
3. Иначе спроси пользователя: описание, файлы, intent

## Формат ответа

```
🔍 **PR #1234** — Краткое название
Автор: @username | Branch: feature/auth → main
Что меняется: 1-2 предложения
Файлы: 3 изменённых, +42 -8 строк
Риски: low/medium/high + почему
Стоит ревьюить: да/нет + почему
```

EOF
```

**Готово. Скил создан. Агент уже умеет им пользоваться.**

Проверим:

```bash
openclaw skills list | grep github-pr-summary
```

В Telegram:
```
Ты: — Что в PR #1842?
```

Ассистент должен:
1. Увидеть триггер «PR»
2. Выбрать скил `github-pr-summary`
3. Применить формат

---

## 🔧 Скил с кодом (helper.py)

Если нужна логика — добавляем Python-скрипт:

```bash
mkdir -p ~/assistant-workspace/skills/jira-quick
cd ~/assistant-workspace/skills/jira-quick

cat > SKILL.md << 'EOF'
---
name: jira-quick
description: Fetch Jira ticket summary via REST API.
emoji: 🎫
model: minimax/MiniMax-M2.7
---

# Jira Quick

Когда пользователь спрашивает про тикет — иди в Jira через helper.py.
EOF

cat > helper.py << 'EOF'
#!/usr/bin/env python3
"""Fetch Jira ticket info via REST API."""
import os
import sys
import json
import urllib.request
import base64

JIRA_URL = os.environ.get("JIRA_URL", "https://yourcompany.atlassian.net")
JIRA_TOKEN = os.environ.get("JIRA_TOKEN")  # API token
JIRA_EMAIL = os.environ.get("JIRA_EMAIL")

def get_ticket(ticket_id: str) -> dict:
    url = f"{JIRA_URL}/rest/api/3/issue/{ticket_id}"
    auth = base64.b64encode(f"{JIRA_EMAIL}:{JIRA_TOKEN}".encode()).decode()
    req = urllib.request.Request(url, headers={"Authorization": f"Basic {auth}"})
    with urllib.request.urlopen(req) as r:
        return json.loads(r.read())

if __name__ == "__main__":
    ticket_id = sys.argv[1]
    data = get_ticket(ticket_id)
    print(json.dumps({
        "key": data["key"],
        "title": data["fields"]["summary"],
        "status": data["fields"]["status"]["name"],
        "assignee": data["fields"]["assignee"]["displayName"] if data["fields"]["assignee"] else None,
    }, indent=2, ensure_ascii=False))
EOF

chmod +x helper.py
```

Теперь ассистент может вызвать `python3 helper.py PROJ-123` когда нужно.

---

## 🛠️ Skill Workshop — редактор скилов

В OpenClaw есть встроенный workshop для работы со скилами:

```bash
# Открыть workshop UI
openclaw tui --local
# → там раздел Skills → Workshop
```

Или через CLI:

```bash
# Создать proposal для нового скила
openclaw skill-workshop create --name "my-cool-skill" \
  --description "Что делает скил"
```

**Skill Workshop** — это git-like процесс:
- Создаёте proposal
- Редактируете SKILL.md
- Применяете (apply)
- Или откатываете (reject)

Это даёт **безопасный** workflow: можно экспериментировать, не ломая рабочие скилы.

---

## Типичные скилы, которые нужны каждому

| Скил | Что делает |
|---|---|
| `jira-quick` | Сводка по тикету |
| `github-pr-summary` | Что в PR |
| `slack-context` | Что обсуждали в канале |
| `meeting-prep` | Подготовка к встрече по агенде + прошлым встречам |
| `standup-report` | Stand-up по вчера/сегодня/блокеры |
| `code-explain` | Объяснить чужой код |
| `weekly-digest` | Недельный дайджест по проекту |
| `release-checklist` | Чеклист перед релизом |
| `onboarding-buddy` | Ответы на вопросы нового члена команды |

**Все 9 пишутся за вечер.**

---

## Что проговариваем в конце

> *«Скилы — это то, что делает вашего ассистента ВАШИМ. Не модели, не память — а скилы. Потому что скилы — это то, что адаптирует ассистента под ВАШУ работу. У обычного чата нет ваших скилов. У IDE-плагина нет ваших скилов. У вашего ассистента — есть. И вы их пишете сами.»*
>
> *«Через неделю у вашего ассистента будет 5-10 скилов. Через месяц — 20. Через год — целая библиотека под вашу работу. И тогда вы поймёте: это невозможно купить ни за какую подписку.»*

---

## Чеклист «шаг 9 пройден»

- [ ] Понимаете структуру SKILL.md
- [ ] Создали минимум 1 свой скил
- [ ] (Опционально) Создали скил с helper-скриптом
- [ ] Понимаете Skill Workshop workflow
- [ ] Список из 5+ идей что автоматизировать скилами

---

## Что дальше

[`10-defeat-time.md`](./10-defeat-time.md) — финальная часть. Как мы теперь побеждаем время.