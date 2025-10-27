==============================
SmartDeckBot — AI Presentation Bot
==============================

Бот делает презентации (.pptx) по теме, которую ты ему отправляешь в Telegram.

------------------------------
1. Создай бота в Telegram
------------------------------
1. Напиши @BotFather
2. Команда: /newbot
3. Укажи имя (например SmartDeckBot)
4. Скопируй токен, пример:
   1234567890:AAHg.....YourToken.....

------------------------------
2. Создай ключ OpenAI
------------------------------
1. Зайди на https://platform.openai.com/api-keys
2. Нажми "Create new secret key"
3. Скопируй ключ вида:
   sk-proj-xxxxxxxxxxxxxxxxxx

------------------------------
3. Загрузка на Render (бесплатно)
------------------------------
1. Создай аккаунт на https://render.com
2. Нажми "New" → "Web Service"
3. Подключи свой GitHub и выбери папку SmartDeckBot
4. В разделе Environment добавь переменные:

   TELEGRAM_TOKEN = твой токен от BotFather
   OPENAI_API_KEY = твой ключ от OpenAI
   WEBHOOK_URL = https://<твой-сайт-на-Render.com>/webhook

5. В поле Start Command вставь:
   gunicorn app:app --bind 0.0.0.0:$PORT

6. Нажми Deploy 🚀

------------------------------
4. Подключи Webhook к Telegram
------------------------------
Когда Render даст ссылку (например):
   https://smartdeckbot.onrender.com

Открой в браузере:
   https://api.telegram.org/bot<ТВОЙ_ТОКЕН>/setWebhook?url=https://smartdeckbot.onrender.com/webhook

Если всё ок, увидишь:
   {"ok":true,"result":true,...}

------------------------------
5. Готово!
------------------------------
Теперь открой своего бота в Telegram и напиши тему.
Через минуту он пришлёт тебе .pptx файл с презентацией!

Автор: Айбар Каиров
Название бота: SmartDeckBot