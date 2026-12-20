import os
import telebot
from openai import OpenAI
from dotenv import load_dotenv

load_dotenv()

TELEGRAM_TOKEN = os.getenv("TELEGRAM_TOKEN")
OPENAI_API_KEY = os.getenv("OPENAI_API_KEY")

# === Выбери один вариант ===

# Вариант 1: OpenAI
client = OpenAI(api_key=OPENAI_API_KEY)

# Вариант 2: xAI (Grok) — раскомментируй эти 2 строки и закомментируй строку выше
# client = OpenAI(
#     api_key=OPENAI_API_KEY,
#     base_url="https://api.x.ai/v1"
# )

bot = telebot.TeleBot(TELEGRAM_TOKEN)

SYSTEM_PROMPT = """
Ты вежливый и полезный ассистент.
Отвечай коротко, чётко и по-человечески.
Не пиши как робот. Без лишних вступлений.
Используй простой язык. Ответы должны быть минималистичными и понятными.
"""

@bot.message_handler(func=lambda message: True)
def handle_message(message):
    user_text = message.text
    if not user_text:
        return

    try:
        response = client.chat.completions.create(
            model="gpt-4o-mini",          # Для xAI замени на "grok-beta"
            messages=[
                {"role": "system", "content": SYSTEM_PROMPT},
                {"role": "user", "content": user_text}
            ],
            temperature=0.7,
            max_tokens=350
        )
        answer = response.choices[0].message.content.strip()
        bot.reply_to(message, answer)

    except Exception as e:
        print(f"Ошибка: {e}")
        bot.reply_to(message, "Сейчас не могу ответить, попробуй чуть позже.")

if __name__ == "__main__":
    print("Бот запущен и работает...")
    bot.infinity_polling(none_stop=True, interval=1)