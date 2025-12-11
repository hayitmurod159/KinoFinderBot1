# KinoFinderBot1
Kino bot
import telebot
import requests
from telebot import types
from deep_translator import GoogleTranslator
import schedule
import time

# --- TOKENLAR ---
BOT_TOKEN = "8026958939:AAEcaC_n1e4R_dyRUz8VxvXmkN-n3r5jvE4"
TMDB_TOKEN = "eyJhbGciOiJIUzI1NiJ9.eyJhdWQiOiIxYWZmNTgzYmJlODExZjJiN2U0YTc3YWNhYWNjYzQyNiIsInN1YiI6IjY5Mzg2ZTI4Y2M0OTFkYWU0YTYzODZlNCIsInNjb3BlcyI6WyJhcGlfcmVhZCJdLCJ2ZXJzaW9uIjoxfQ.wNCie6-spPAHFafnjYdn_BoBHQqQi1xRlpkZHOTqtDw"
CHAT_ID = "@sizning_kanalingiz"

bot = telebot.TeleBot(BOT_TOKEN)

def get_recommend(category="multi"):
    headers = {"Authorization": f"Bearer {TMDB_TOKEN}", "accept": "application/json"}

    if category == "Kino":
        url = f"https://api.themoviedb.org/3/discover/movie?primary_release_date.gte=2000-01-01&sort_by=popularity.desc"
    elif category == "Drama":
        url = f"https://api.themoviedb.org/3/discover/movie?primary_release_date.gte=2000-01-01&with_genres=18&sort_by=popularity.desc"
    elif category == "Anime" or category == "Serial":
        url = f"https://api.themoviedb.org/3/tv/popular"
    else:
        url = f"https://api.themoviedb.org/3/discover/movie?primary_release_date.gte=2000-01-01&sort_by=popularity.desc"

    r = requests.get(url, headers=headers).json()
    if "results" in r:
        return r["results"][:10]
    return []

def send_recommendations():
    categories = ["Kino", "Drama", "Anime", "Serial"]
    for category in categories:
        movies = get_recommend(category)
        for movie in movies:
            title = movie.get("title") or movie.get("name", "Noma'lum")
            overview = movie.get("overview", "Tavsif mavjud emas.")
            translated_overview = GoogleTranslator(source='auto', target='uz').translate(overview)
            date = movie.get("release_date") or movie.get("first_air_date", "Sanasi yo'q")
            language = movie.get("original_language", "Noma'lum")
            poster_path = movie.get("poster_path")
            caption = f"🎬 {title}\n📅 {date}\n🌐 Til: {language}\n\n{translated_overview}"

            if poster_path:
                poster_url = "https://image.tmdb.org/t/p/w500" + poster_path
                markup = types.InlineKeyboardMarkup()
                movie_id = movie.get("id")
                media_type = movie.get("media_type", "movie")
                btn_trailer = types.InlineKeyboardButton(
                    "🎥 Trailer",
                    url=f"https://www.themoviedb.org/{media_type}/{movie_id}"
                )
                markup.add(btn_trailer)
                bot.send_photo(CHAT_ID, poster_url, caption=caption, reply_markup=markup)
            else:
                bot.send_message(CHAT_ID, caption)

@bot.message_handler(commands=['start'])
def start(message):
    bot.reply_to(message, "Salom! 🎬\nMen sizga Kino, Drama, Serial va Animiyalarning tavsiyalarini yuboraman!\nHar kuni yangiliklar bilan.")

schedule.every().day.at("10:00").do(send_recommendations)

while True:
    schedule.run_pending()
    time.sleep(60)
pyTelegramBotAPI
requests
deep-translator
schedule
worker: python bot.py
