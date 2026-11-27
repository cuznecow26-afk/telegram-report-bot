# telegram-report-bot
[bot.py](https://github.com/user-attachments/files/35525779/bot.py)
import datetime
from telegram import Update
from telegram.ext import (
    Application, CommandHandler, MessageHandler,
    ConversationHandler, filters, ContextTypes,
)

# ВСТАВЬ СВОЙ ТОКЕН СЮДА (внутри кавычек)
TOKEN = "9039771958:AAExOMzY5kEa_-VlW4OS6rFGupKhSD1Ccr0"

# Шаги диалога (теперь их 6)
Q_NAME, Q_ORDERS, Q_TIME, Q_BOSH, Q_EARNINGS, Q_PLAN = range(6)

QUESTIONS = {
    Q_NAME: "Введи ФИО:",
    Q_ORDERS: "Введи заказы в работе (если нет, напиши 'Нет'):",
    Q_TIME: "Введи хронологию дня (время и события):",
    Q_BOSH: "Введи текст про работу (или другое доп. задание):",
    Q_EARNINGS: "Введи сумму заработка (если нет, напиши 'Нет'):",
    Q_PLAN: "Введи план на следующий рабочий день:",
}

def get_next_work_date():
    """Вычисляет дату на следующий день. Если воскресенье - переносит на понедельник."""
    tomorrow = datetime.date.today() + datetime.timedelta(days=1)
    if tomorrow.weekday() == 6:
        tomorrow += datetime.timedelta(days=1)
    return tomorrow.strftime("%d.%m")

async def start(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    """Сброс и начало нового отчета"""
    ctx.user_data.clear()
    await update.message.reply_text("Начинаем заполнение отчета!\n\n" + QUESTIONS[Q_NAME])
    return Q_NAME

async def handle_name(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    ctx.user_data["name"] = update.message.text
    await update.message.reply_text(QUESTIONS[Q_ORDERS])
    return Q_ORDERS

async def handle_orders(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    ctx.user_data["orders"] = update.message.text
    await update.message.reply_text(QUESTIONS[Q_TIME])
    return Q_TIME

async def handle_time(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    ctx.user_data["time"] = update.message.text
    await update.message.reply_text(QUESTIONS[Q_BOSH])
    return Q_BOSH

async def handle_bosh(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    ctx.user_data["bosh"] = update.message.text
    await update.message.reply_text(QUESTIONS[Q_EARNINGS]) # Теперь спрашиваем заработок
    return Q_EARNINGS

async def handle_earnings(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    ctx.user_data["earnings"] = update.message.text
    await update.message.reply_text(QUESTIONS[Q_PLAN])
    return Q_PLAN

async def handle_plan(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    ctx.user_data["plan"] = update.message.text
    plan_date = get_next_work_date()

    # Собираем текст (добавили строку про заработок)
    report_text = (
        f"**ФИО:** {ctx.user_data['name']}\n\n"
        f"**Заказы в работе**\n{ctx.user_data['orders']}\n\n"
        f"**Время нахождения в течении дня**\n{ctx.user_data['time']}\n\n"
        f"{ctx.user_data['bosh']}\n\n"
        f"**Заработок:** {ctx.user_data['earnings']}\n\n"
        f"**План на {plan_date}**\n{ctx.user_data['plan']}"
    )

    await update.message.reply_text(
        text=f"✅ Отчет готов!\n\n{report_text}",
        parse_mode="Markdown"
    )
    return ConversationHandler.END

async def cancel(update: Update, ctx: ContextTypes.DEFAULT_TYPE) -> int:
    await update.message.reply_text("Отменено. Напиши /start чтобы начать заново.")
    return ConversationHandler.END

def main() -> None:
    app = Application.builder().token(TOKEN).build()

    conv = ConversationHandler(
        entry_points=[CommandHandler("start", start)],
        states={
            Q_NAME: [MessageHandler(filters.TEXT & ~filters.COMMAND, handle_name)],
            Q_ORDERS: [MessageHandler(filters.TEXT & ~filters.COMMAND, handle_orders)],
            Q_TIME: [MessageHandler(filters.TEXT & ~filters.COMMAND, handle_time)],
            Q_BOSH: [MessageHandler(filters.TEXT & ~filters.COMMAND, handle_bosh)],
            Q_EARNINGS: [MessageHandler(filters.TEXT & ~filters.COMMAND, handle_earnings)],
            Q_PLAN: [MessageHandler(filters.TEXT & ~filters.COMMAND, handle_plan)],
        },
        # ДОБАВЛЕНО: если нажать /start, он сработает в любом месте диалога
        fallbacks=[CommandHandler("start", start), CommandHandler("cancel", cancel)],
        allow_reentry=True # Разрешает перезапускать бота командой /start
    )
    
    app.add_handler(conv)
    print("Бот запущен...")
    app.run_polling()

if __name__ == "__main__":
    main()
