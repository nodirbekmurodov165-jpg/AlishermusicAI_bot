import os
import threading
from http.server import BaseHTTPRequestHandler, HTTPServer
import telebot

BOT_TOKEN = os.getenv("9256229061:AAF3LVIWCn-owcMsy65HPPariuuLpDNriKQ")
if not 9256229061:AAF3LVIWCn-owcMsy65HPPariuuLpDNriKQ:
    raise ValueError("BOT_TOKEN topilmadi! Hosting sozlamalariga 9256229061:AAF3LVIWCn-owcMsy65HPPariuuLpDNriKQ kiriting.")

bot = telebot.TeleBot(9256229061:AAF3LVIWCn-owcMsy65HPPariuuLpDNriKQ
)

@bot.message_handler(commands=["start"])
def send_welcome(message):
    bot.reply_to(
        message,
        "Salom! Men 24/7 ishlaydigan Telegram botman.\n"
        "Menga biror xabar yozing yoki /help buyrug'ini bering."
    )


@bot.message_handler(commands=["help"])
def send_help(message):
    bot.reply_to(
        message,
        "Mavjud buyruqlar:\n"
        "/start - Botni ishga tushirish\n"
        "/help - Yordam"
    )


@bot.message_handler(func=lambda message: True)
def echo_message(message):
    bot.reply_to(message, f"Siz yozdingiz: {message.text}")


class HealthHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.send_header("Content-type", "text/plain")
        self.end_headers()
        self.wfile.write(b"Bot 24/7 ishlayapti!")

    def log_message(self, format, *args):
        pass


def run_health_server():
    port = int(os.environ.get("PORT", 8080))
    server = HTTPServer(("0.0.0.0", port), HealthHandler)
    server.serve_forever()


if __name__ == "__main__":
    threading.Thread(target=run_health_server, daemon=True).start()
    print("Bot ishga tushdi...")
    bot.infinity_polling(skip_pending=True)
