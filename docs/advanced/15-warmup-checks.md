# Шаг 0: Разогрев — проверка окружения

> **Время на воркшопе**: 5 минут
> **Цель**: каждый участник видит зелёную галку в своём терминале и готов к live-coding

---

## Что делаем

1. Проверяем Node.js, Python, Docker
2. Проверяем что OpenClaw установлен
3. Проверяем что Telegram-канал доступен
4. Создаём workspace для ассистента

---

## 1. Базовые проверки (одной пачкой)

Скопируй и запусти:

```bash
echo "=== Node ===" && node --version
echo "=== Python ===" && python3 --version
echo "=== Docker ===" && docker --version && docker compose version
echo "=== OpenClaw ===" && openclaw --version
echo "=== Gateway ===" && openclaw gateway status 2>&1 | head -5
```

**Ожидаемый ответ** (примерно):

```
=== Node === v22.22.3 (или 18+)
=== Python === Python 3.11+
=== Docker === Docker version 24+ и Docker Compose v2+
=== OpenClaw === OpenClaw 2026.7.1
=== Gateway === local · ws://127.0.0.1:18789 · running
```

**Что проговариваем**:

> *«Если у вас что-то красное — поднимите руку, поможем. Не надо гуглить ошибки 15 минут — у нас в группе есть опытные ребята. Синий экран смерти — это нормально, особенно на Windows.»*
>
> *«Через 5 минут у каждого будет зелёная галка. И значит ваш ассистент может начать жить.»*

---

## 2. Проверка Telegram-канала

```bash
openclaw channels list
```

**Ожидаемый ответ**:
```
Chat channels:
- Telegram default: installed, configured, enabled, token=config
```

Если канала нет — его подключим в [`02-installation.md`](./02-installation.md), шаге 2.

**Что проговариваем**:

> *«Telegram — это самый дешёвый способ поговорить с агентом. Вы 8 часов в день в Telegram. Зачем вам отдельное приложение, если агент может жить в вашем мессенджере?»*

---

## 3. Создаём workspace ассистента

```bash
# Создаём папку
mkdir -p ~/assistant-workspace
cd ~/assistant-workspace

# Инициализируем git (даже если не будете пушить — пригодится)
git init
git checkout -b main
```

> 💡 *Workspace = папка с файлами. Не magic. Просто plain markdown и конфиги. Можете посмотреть что внутри через `ls -la` в любой момент.*

---

## 4. Регистрируем агента в OpenClaw

```bash
openclaw agents add my-assistant \
  --workspace ~/assistant-workspace \
  --name "Мой ассистент" \
  --theme "personal" \
  --emoji "🕶️"
```

**Что произошло**:

- OpenClaw создал конфиг агента в `~/.openclaw/agents/my-assistant/`
- Workspace ассистента = `~/assistant-workspace`
- Агент получил имя, тему и эмодзи (это видно в WebChat)

Проверим:

```bash
openclaw agents list
```

**Ожидаемый ответ**:
```
Agent ID          Name              Workspace                  Theme
my-assistant      Мой ассистент     /home/you/assistant-ws     personal 🕶️
```

---

## 5. Открываем WebChat (бонус)

Если Gateway работает — открой в браузере:

```
http://127.0.0.1:18789
```

Увидишь панель агента. Можно потыкать, написать «привет» — ответит.

**Что проговариваем**:

> *«WebChat — это наш второй интерфейс после Telegram. Один и тот же агент. Один и тот же контекст. Сейчас мы говорили с ним из терминала, через минуту — из Telegram. Это и есть мульти-интерфейсность.»*

---

## Чеклист «шаг 0 пройден»

- [ ] Node, Python, Docker работают
- [ ] `openclaw --version` показывает 2026.7+
- [ ] `openclaw gateway status` показывает `running`
- [ ] Telegram-канал в `openclaw channels list`
- [ ] Workspace `~/assistant-workspace` создан
- [ ] Агент `my-assistant` зарегистрирован

Если все галочки — переходи к [`01-why-personal-assistant.md`](./01-why-personal-assistant.md).

---

## Troubleshooting

### `openclaw: command not found`

OpenClaw не установлен. Поставь:

```bash
npm install -g openclaw@latest
```

Если не помогло — см. [`02-installation.md`](./02-installation.md), шаг 2.

### `Gateway not running`

```bash
openclaw gateway start
openclaw gateway status
```

### `Permission denied` при `agents add`

Не хватает прав на workspace. Дай:

```bash
sudo chown -R $USER:$USER ~/assistant-workspace
```

### Docker не установлен

```bash
# Ubuntu
sudo apt update && sudo apt install docker.io docker-compose-plugin
sudo usermod -aG docker $USER
# После этого — перелогиниться

# macOS
# Поставь Docker Desktop: https://docker.com/products/docker-desktop/
```

### На Windows

**Настоятельно рекомендую WSL2**:
```powershell
wsl --install
```
Поставь Ubuntu внутри WSL и работай там. Воркшоп рассчитан на Linux/macOS.

---

## Что дальше

[`01-why-personal-assistant.md`](./01-why-personal-assistant.md) — вдохновляющая часть. Кейсы и боли, которые мы будем решать.