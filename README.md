# - InlineKeyboardButton, InlineKeyboardMarkup, Update
from telegram.ext import Updater, CommandHandler, CallbackContext

# ضع التوكن بتاع البوت اللي خدته من BotFather هنا
TOKEN = "حط_التوكن_هنا"

# رابط المشروع أو أي لينك عايز يظهر في الزر
PROJECT_URL = "https://codepen.io/Yousery-Elkholy/pen/ByjQBZN"

# دالة البداية /start
def start(update: Update, context: CallbackContext):
    keyboard = [
        [InlineKeyboardButton("افتح المشروع", url=PROJECT_URL)]
    ]
    reply_markup = InlineKeyboardMarkup(keyboard)
    update.message.reply_text("جرّبوا مشروع الأزرار التفاعلية الجديدة!", reply_markup=reply_markup)

def main():
    updater = Updater(TOKEN, use_context=True)
    dispatcher = updater.dispatcher

    dispatcher.add_handler(CommandHandler("start", start))

    # تشغيل البوت
    updater.start_polling()
    updater.idle()

if __name__ == "__main__":
    main()

bottelegram-bot
البوت TOKEN = 'فهمان بوت 2025' # ده المفتاح بتاعك من BotFather # رابط مشروعك على CodePen PROJECT_URL = 'https://codepen.io/Yousery-Elkholy/pen/ByjQBZN' def start(update, context): # إنشاء زر Inline Button يفتح المشروع keyboard = [[InlineKeyboardButton("افتح المشروع", url=PROJECT_URL)]] reply_markup = InlineKeyboardMarkup(keyboard) # إرسال رسالة ترحيبية مع الزر update.message.reply_text( "جربوا مشروع الأزرار التفاعلي الجديد!", reply_markup=reply_markup ) def main(): updater = Updater(TOKEN, use_context=True) dp = updater.dispatcher # الأمر /start dp.add_handler(CommandHandler("start", start)) # تشغيل البوت updater.start_polling() updater.idle() if __name__ == '__main__': main() 

1️⃣ ثبت مكتبة python-telegram-bot: 

pip install python-telegram-bot 

python-telegram-bot

6. شغل البوت:

telegram.ext InlineKeyboardButton, InlineKeyboardMarkup, Update
from telegram.ext import Updater, CommandHandler, CallbackContext

# ضع التوكن بتاع البوت اللي خدته من BotFather هنا
TOKEN = "حط_التوكن_هنا"

# رابط المشروع أو أي لينك عايز يظهر في الزر
PROJECT_URL = "https://codepen.io/Yousery-Elkholy/pen/ByjQBZN"

# دالة البداية /start
def start(update: Update, context: CallbackContext):
    keyboard = [
        [InlineKeyboardButton("افتح المشروع", url=PROJECT_URL)]
    ]
    reply_markup = InlineKeyboardMarkup(keyboard)
    update.message.reply_text("جرّبوا مشروع الأزرار التفاعلية الجديدة!", reply_markup=reply_markup)

def main():
    updater = Updater(TOKEN, use_context=True)
    dispatcher = updater.dispatcher
   t.me/Fahman2025_bot.    setuserpic
   
    dispatcher.add_handler(CommandHandler("start", start))

    # تشغيل البوت
    updater.start_polling()
    updater.idle()

if __name__ == "__main__":
    main()
