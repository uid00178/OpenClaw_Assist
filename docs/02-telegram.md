# Шаг 2: Telegram — бот стал ассистентом (5 мин)

> **Цель**: бот отвечает вам в Telegram. Это ваш первый контакт с вашим ассистентом.

---

## Что делаем

1. Создаём бота через @BotFather
2. Получаем токен
3. Подключаем к OpenClaw
4. Тестируем

---

## 1. @BotFather (2 минуты)

1. Откройте Telegram
2. Найдите `@BotFather`
3. Напишите `/newbot`
4. Имя: `My Personal Assistant`
5. Username: `my_pa_<ваш_id>_bot` (любой, заканчивается на `bot`)
6. **Скопируйте токен** — придёт сообщением

Токен выглядит как `1234567890:AAH...` — длинная строка.

---

## 2. Получаем свой chat_id (30 секунд)

1. Откройте своего нового бота, нажмите `/start`
2. В браузере:
   ```
   https://api.telegram.org/bot<ТОКЕН>/getUpdates
   ```
3. Найдите `"chat":{"id":123456789}` — это ваш ID

---

## 3. Подключаем к OpenClaw (1 минута)

```bash
export TELEGRAM_TOKEN="ваш_токен_сюда"
# export MY_CHAT_ID="ваш_id_сюда"  # chat_id понадобится позже для фильтрации (опционально)

# 3.1 Регистрируем Telegram-канал.
# В CLI `channels add` использует --channel (не позиционный аргумент)
# и --bot-token (не --token). Привязка к агенту — отдельной командой `bind`.

openclaw channels add \
  --channel telegram \
  --bot-token "$TELEGRAM_TOKEN" \
  --account my-assistant \
  --name "my-assistant"

# 3.2 Привязываем канал к нашему агенту (формат: telegram:<account-id>)
openclaw agents bind --agent my-assistant --bind "telegram:my-assistant"
```

**Ожидаемый ответ**:
```
✓ Channel 'telegram' configured (account: my-assistant)
✓ Agent 'my-assistant' bound to 'telegram:my-assistant'
```

---

## 4. Тест (30 секунд)

Напишите боту в Telegram:
```
Привет, кто ты?
```

Через 5-30 секунд:
```
Привет! Я — твой персональный ассистент 🕶️.
Я работаю на OpenClaw. У меня пока нет контекста —
но я уже умею отвечать. Расскажи мне о себе!
```

> 🎉 **У вас живой ассистент в Telegram.** Сейчас он generic — но через шаги 3-4 он станет вашим.

---

## 🎙 Что проговариваем ведущему

> *«Стоп. Поздравляю — у вас работающий ассистент. Через 10 минут он будет знать ваш контекст, помнить прошлое и инициировать утреннюю сводку. Сейчас он generic. Скоро — ваш.»*

---

## Чеклист «шаг 2 пройден»

- [ ] Бот создан через @BotFather
- [ ] `openclaw channels list --all` показывает `telegram:my-assistant`
- [ ] `openclaw agents bindings --agent my-assistant` показывает `telegram:my-assistant`
- [ ] Бот ответил на тестовое сообщение
- [ ] Сохранили `TELEGRAM_TOKEN`

---

## 🚨 Troubleshooting

### Бот молчит
```bash
openclaw channels logs --channel telegram --tail 20
```
Чаще всего: токен неправильный или `/start` не нажат.

### `openclaw: agent not found`
```bash
openclaw agents list
# Если пусто — повторите Шаг 1.3
```

### Permission denied на токен
Проверьте что выставили `export TELEGRAM_TOKEN=...` в текущей сессии.

---

## Дальше

[`03-master-setup.md`](./03-master-setup.md) — **главный wow-момент воркшопа.** За 5 минут получаем всё остальное.