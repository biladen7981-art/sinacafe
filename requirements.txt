from telegram import Update
from telegram.ext import ApplicationBuilder, ContextTypes, CommandHandler

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(f'ሰላም! {update.effective_user.first_name}, ወደ ሲናካፌ ቦት እንኳን ደህና መጡ።')

if name == 'main':
    bot_token = 9155463406:AAGOI5j_x87gwzBZyDk2joZz71dLPUzjWX0
    app = ApplicationBuilder().token(bot_token).build()

    app.add_handler(CommandHandler('start', start))

    app.run_polling()
