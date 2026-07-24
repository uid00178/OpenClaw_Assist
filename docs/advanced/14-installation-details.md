# Шаг 2: Установка OpenClaw

> **Время на воркшопе**: 10 минут
> **Цель**: у всех участников живой OpenClaw с настроенным Telegram

---

## Что делаем

1. Устанавливаем OpenClaw (если нет)
2. Настраиваем первый запуск (`openclaw onboard`)
3. Подключаем Telegram-канал
4. Проверяем что бот отвечает

---

## 1. Установка

### Linux / macOS

```bash
# Node 18+ обязателен
node --version

# Ставим глобально
npm install -g openclaw@latest

# Проверка
openclaw --version
```

**Ожидаемый ответ**: `OpenClaw 2026.7+`

### Windows (WSL2)

```powershell
# Установить WSL2
wsl --install -d Ubuntu
```

Дальше всё как в Linux внутри WSL.

### macOS через Homebrew (альтернатива)

```bash
brew install openclaw
```

### Docker (для пуристов)

```bash
docker pull openclaw/openclaw:latest
docker run -it --rm \
  -v ~/.openclaw:/root/.openclaw \
  -v ~/assistant-workspace:/workspace \
  openclaw/openclaw:latest
```

---

## 2. Первый запуск — `onboard`

OpenClaw при первом запуске проведёт вас через guided setup:

```bash
openclaw onboard
```

**Что спросит** (и что отвечать):

```
? Gateway mode → local
? Gateway port → 18789 (default)
? Default agent name → my-assistant
? Default agent workspace → ~/assistant-workspace
? Primary model provider → minimax (рекомендуем)
? Primary model → minimax/MiniMax-M3
? Fallback providers → (пропустить, добавим позже)
? Memory plugin → memory-core
? Skill workshop → enable
? Telegram channel → setup later (настроим отдельно)
```

> 💡 *Если что-то пошло не так — `openclaw onboard` можно запустить сколько угодно раз. Это не инсталляция Windows 95, это конфиг.*

---

## 3. Gateway: запуск и проверка

```bash
# Запустить (если ещё не запущен)
openclaw gateway start

# Проверить
openclaw gateway status
```

**Ожидаемый ответ**:
```
Gateway service: running (pid 2146, state active)
WebSocket: ws://127.0.0.1:18789 (local loopback)
```

**Что проговариваем**:

> *«Gateway — это сердце OpenClaw. Он живёт на вашей машине, слушает localhost:18789. Никто извне не может к нему подключиться, если вы не настроите Tailscale или не откроете порт. По умолчанию — безопасно.»*

---

## 4. Подключаем Telegram

### Шаг 4.1: создаём бота через @BotFather

1. Откройте Telegram
2. Найдите `@BotFather`
3. Напишите `/newbot`
4. Придумайте имя: `My Personal Assistant`
5. Придумайте username: `my_personal_assistant_bot` (должен заканчиваться на `bot`)
6. **Скопируйте токен** — это будет ваш `TELEGRAM_BOT_TOKEN`

### Шаг 4.2: получаем свой chat_id

1. Напишите своему новому боту любое сообщение (`/start`)
2. В браузере откройте:
   ```
   https://api.telegram.org/bot<TOKEN>/getUpdates
   ```
3. Найдите свой `chat.id` в JSON-ответе

### Шаг 4.3: подключаем к OpenClaw

```bash
openclaw channels add telegram \
  --name "my-assistant" \
  --token "$TELEGRAM_BOT_TOKEN" \
  --allow-from "<ваш_chat_id>" \
  --agent "my-assistant"
```

**Ожидаемый ответ**:
```
✓ Channel 'telegram' configured for agent 'my-assistant'
✓ Allowed senders: [your_chat_id]
✓ Bot @my_personal_assistant_bot is now linked
```

### Шаг 4.4: тестируем

Напишите боту в Telegram:
```
Привет, кто ты?
```

**Ожидаемый ответ** (через 5-30 сек):
```
Привет! Я — твой персональный ассистент 🕶️.
Я работаю на OpenClaw. У меня пока нет контекста,
но я уже умею отвечать. Расскажи мне о себе!
```

> *«Вот. Это он. Ваш ассистент. Сейчас он как новорождённый — умеет дышать и говорить. Через час работы он будет знать вас, помнить, иметь скилы. Но главное — он уже ВАШ, не чужой.»*

> 🎉 **Если бот ответил — ваш ассистент живой. Он пока не знает вас, не помнит, не имеет скилов — но он уже работает. Дальше мы научим его.**

---

## 5. Проверка всей цепочки

```bash
# Статус
openclaw status

# Список агентов
openclaw agents list

# Список каналов
openclaw channels list

# Логи канала (если что-то не работает)
openclaw channels logs --channel telegram --tail 50
```

**Что проговариваем**:

> *«Если бот молчит — не паникуем. Смотрим `channels logs`. 80% проблем — неправильный токен или не разрешён chat_id. 15% — Gateway не запущен. 5% — вы забыли написать ему /start.»*

---

## 🛠️ Troubleshooting

### `openclaw: command not found` после установки

```bash
# Проверь PATH
echo $PATH | grep npm

# Если нет — добавь
echo 'export PATH=$PATH:$(npm config get prefix)/bin' >> ~/.bashrc
source ~/.bashrc
```

### Бот не отвечает в Telegram

1. **Проверь токен**: `openclaw channels list` — должен быть `enabled`
2. **Проверь chat_id**: в `@userinfobot` посмотри свой id
3. **Проверь логи**: `openclaw channels logs --channel telegram --tail 50`
4. **Проверь Gateway**: `openclaw gateway status`

### `model: 402 Insufficient Balance`

Не оплачен провайдер моделей. Пополни в кабинете провайдера или смени модель.

### `Gateway port already in use`

```bash
# Найди кто занял
lsof -i :18789

# Или поменяй порт
openclaw config set gateway.port 19001
openclaw gateway restart
```

---

## Чеклист «шаг 2 пройден»

- [ ] `openclaw --version` работает
- [ ] `openclaw gateway status` показывает running
- [ ] Telegram-бот создан через BotFather
- [ ] `openclaw channels list` показывает telegram как enabled
- [ ] Бот ответил на тестовое сообщение

---

## Что дальше

[`03-models.md`](./03-models.md) — как выбирать модели и почему мы любим MiniMax-M3.