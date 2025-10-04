# -
bottelegram-bot
البوت TOKEN = 'فهمان بوت 2025' # ده المفتاح بتاعك من BotFather # رابط مشروعك على CodePen PROJECT_URL = 'https://codepen.io/Yousery-Elkholy/pen/ByjQBZN' def start(update, context): # إنشاء زر Inline Button يفتح المشروع keyboard = [[InlineKeyboardButton("افتح المشروع", url=PROJECT_URL)]] reply_markup = InlineKeyboardMarkup(keyboard) # إرسال رسالة ترحيبية مع الزر update.message.reply_text( "جربوا مشروع الأزرار التفاعلي الجديد!", reply_markup=reply_markup ) def main(): updater = Updater(TOKEN, use_context=True) dp = updater.dispatcher # الأمر /start dp.add_handler(CommandHandler("start", start)) # تشغيل البوت updater.start_polling() updater.idle() if __name__ == '__main__': main() 

1️⃣ ثبت مكتبة python-telegram-bot: 

pip install python-telegram-bot 

python-telegram-bot

6. شغل البوت:

