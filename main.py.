
import os
import random
import logging
from collections import Counter

from telegram import Update
from telegram.ext import (
    Application,
    CommandHandler,
    ContextTypes,
)

logging.basicConfig(level=logging.INFO)
TOKEN = os.getenv("BOT_TOKEN")

# Активные игры
games = {}

# Пользователи, которые запустили бота в личке
dm_ready = set()

CLUES = [
    "Сигнализация была отключена в 22:09 кодом CURATOR-01.",
    "Куратор утверждает, что покинул музей в 21:50.",
    "Окно галереи было открыто, но пыль на внутренней защёлке не нарушена.",
    "Камера наблюдения отключилась в 22:08 вручную.",
    "Осколки стекла лежали преимущественно снаружи окна.",
    "Мокрые следы начинались возле подсобного помещения, а не у окна.",
    "Уборщица закончила мытьё пола в 21:30.",
    "Охранник видел человека возле комнаты управления в 22:05.",
    "Техник официально закончил смену в 21:45.",
    "Только куратор имел доступ к коду CURATOR-01.",
    "Камера у главного выхода не зафиксировала уход куратора в 21:50.",
    "В журнале указано, что сигнализацию отключили за минуту до исчезновения экспоната."
]

SUSPECTS = {
    1: "Алексей — куратор",
    2: "Виктор — охранник",
    3: "Марина — уборщица",
    4: "Олег — техник"
}

CORRECT_ANSWER = 1


def get_game(chat_id):
    return games.get(chat_id)


async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user = update.effective_user

    if update.effective_chat.type == "private":
        dm_ready.add(user.id)

        await update.message.reply_text(
            "Добро пожаловать в ГРАНЬ!\n\n"
            "Ты готов получать секретные улики.\n"
            "Теперь вернись в игровую группу.\n\n"
            "Команды:\n"
            "/newgame — создать игру\n"
            "/join — присоединиться\n"
            "/rules — правила игры"
        )
    else:
        await update.message.reply_text(
            "Привет! Чтобы получать секретные улики, "
            "сначала нажми Start в личном чате со мной."
        )


async def newgame(update: Update, context: ContextTypes.DEFAULT_TYPE):
    chat_id = update.effective_chat.id

    if update.effective_chat.type == "private":
        await update.message.reply_text(
            "Создавать игровые комнаты нужно в группе."
        )
        return

    existing = get_game(chat_id)

    if existing and existing["status"] != "finished":
        await update.message.reply_text(
            "В этой группе уже есть активная игра!"
        )
        return

    games[chat_id] = {
        "status": "waiting",
        "players": {},
        "votes": {},
        "clues": {}
    }

    await update.message.reply_text(
        "🔍 ГРАНЬ — новая комната создана!\n\n"
        "Для участия каждый игрок должен:\n"
        "1. Открыть бота в личке и нажать Start.\n"
        "2. Вернуться сюда и написать /join.\n\n"
        "Нужно от 5 до 12 игроков.\n\n"
        "Когда все соберутся, напиши /startgame"
    )


async def join(update: Update, context: ContextTypes.DEFAULT_TYPE):
    chat_id = update.effective_chat.id
    user = update.effective_user
    game = get_game(chat_id)

    if not game or game["status"] != "waiting":
        await update.message.reply_text(
            "Сначала создайте комнату командой /newgame."
        )
        return

    if user.id in game["players"]:
        await update.message.reply_text("Ты уже в игре!")
        return

    if len(game["players"]) >= 12:
        await update.message.reply_text("Комната заполнена!")
        return

    if user.id not in dm_ready:
        await update.message.reply_text(
            "Сначала открой бота в личке и нажми Start."
        )
        return

    game["players"][user.id] = user.full_name

    await update.message.reply_text(
        f"✅ {user.full_name} присоединился!\n"
        f"Игроков: {len(game['players'])}/12"
    )


async def startgame(update: Update, context: ContextTypes.DEFAULT_TYPE):
    chat_id = update.effective_chat.id
    game = get_game(chat_id)

    if not game or game["status"] != "waiting":
        await update.message.reply_text("Нет ожидающей игры.")
        return

    count = len(game["players"])

    if count < 5:
        await update.message.reply_text(
            f"Нужно минимум 5 игроков. Сейчас: {count}."
        )
        return

    if count > 12:
        return

    shuffled = CLUES.copy()
    random.shuffle(shuffled)

    player_ids = list(game["players"].keys())

    # Распределяем все улики между участниками
    for index, clue in enumerate(shuffled):
        player_id = player_ids[index % count]
        game["clues"].setdefault(player_id, []).append(clue)

    game["status"] = "playing"

    await update.message.reply_text(
        "🚨 ДЕЛО №001 — ЗАПЕРТАЯ ГАЛЕРЕЯ\n\n"
        "Из музея исчез ценный экспонат.\n"
        "Окно открыто, сигнализация отключена.\n"
        "Ваша задача — вычислить виновного.\n\n"
        "Каждый получил личные улики.\n"
        "Делитесь ими друг с другом!\n\n"
        "Подозреваемые:\n"
        "1. Алексей — куратор\n"
        "2. Виктор — охранник\n"
        "3. Марина — уборщица\n"
        "4. Олег — техник\n\n"
        "Обсуждайте дело и голосуйте:\n"
        "/vote 1 — Алексей\n"
        "/vote 2 — Виктор\n"
        "/vote 3 — Марина\n"
        "/vote 4 — Олег\n\n"
        "Когда все проголосуют, бот откроет результат."
    )

    # Отправляем личные улики
    for player_id, clues in game["clues"].items():
        message = "🕵️ ТВОИ СЕКРЕТНЫЕ УЛИКИ:\n\n"
        message += "\n\n".join(
            f"• {clue}" for clue in clues
        )
        message += (
            "\n\nНе пересылай это сообщение автоматически. "
            "Обсуди информацию с командой!"
        )

        try:
            await context.bot.send_message(
                chat_id=player_id,
                text=message
            )
        except Exception:
            await update.message.reply_text(
                "Не удалось отправить личную улику одному игроку."
            )


async def vote(update: Update, context: ContextTypes.DEFAULT_TYPE):
    chat_id = update.effective_chat.id
    user_id = update.effective_user.id
    game = get_game(chat_id)

    if not game or game["status"] != "playing":
        await update.message.reply_text("Сейчас нет активного голосования.")
        return

    if user_id not in game["players"]:
        await update.message.reply_text("Ты не участвуешь в этой игре.")
        return

    if not context.args:
        await update.message.reply_text(
            "Используй: /vote 1, /vote 2, /vote 3 или /vote 4"
        )
        return

    try:
        choice = int(context.args[0])
    except ValueError:
        await update.message.reply_text("Нужно указать номер подозреваемого.")
        return

    if choice not in SUSPECTS:
        await update.message.reply_text("Выбери число от 1 до 4.")
        return

    game["votes"][user_id] = choice

    voted = len(game["votes"])
    total = len(game["players"])

    await update.message.reply_text(
        f"Голос принят! 🗳\n"
        f"Проголосовало: {voted}/{total}"
    )

    if voted == total:
        await finish_game(update, game)


async def finish_game(update: Update, game):
    results = Counter(game["votes"].values())

    highest = max(results.values())
    winners = [
        suspect for suspect, votes in results.items()
        if votes == highest
    ]

    result_text = "🏁 РАССЛЕДОВАНИЕ ЗАВЕРШЕНО!\n\n"
    result_text += "Результаты голосования:\n"

    for number, name in SUSPECTS.items():
        result_text += (
            f"{number}. {name} — {results.get(number, 0)} голосов\n"
        )

    if len(winners) == 1:
        selected = winners[0]
        result_text += f"\nКоманда выбрала: {SUSPECTS[selected]}.\n"

        if selected == CORRECT_ANSWER:
            result_text += "\n🎉 ПРАВИЛЬНО! Вы раскрыли дело!"
        else:
            result_text += "\n❌ Ошибка! Виновный остался безнаказанным."
    else:
        result_text += "\n🤝 Ничья! Команда не смогла договориться."

    result_text += (
        "\n\n🔎 ПРАВДА:\n"
        "Виновник — Алексей, куратор.\n\n"
        "Он использовал собственный код для отключения "
        "сигнализации, остановил камеры и инсценировал "
        "проникновение через окно. Осколки и следы "
        "были частью постановки.\n\n"
        "Спасибо за игру в ГРАНЬ!"
    )

    game["status"] = "finished"

    await update.message.reply_text(result_text)


async def status(update: Update, context: ContextTypes.DEFAULT_TYPE):
    game = get_game(update.effective_chat.id)

    if not game:
        await update.message.reply_text("Комната не создана.")
        return

    await update.message.reply_text(
        f"🎮 Статус: {game['status']}\n"
        f"👥 Игроков: {len(game['players'])}/12\n"
        f"🗳 Голосов: {len(game['votes'])}"
    )


async def rules(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "📜 ПРАВИЛА ГРАНИ\n\n"
        "1. Соберите от 5 до 12 игроков.\n"
        "2. Каждый получает секретные улики.\n"
        "3. Обсуждайте информацию в группе.\n"
        "4. Сопоставляйте факты и ищите противоречия.\n"
        "5. Каждый игрок голосует за подозреваемого.\n"
        "6. После голосования бот раскрывает правду.\n\n"
        "Главное правило: победить можно только сообща!"
    )


async def help_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "/newgame — создать комнату\n"
        "/join — присоединиться\n"
        "/startgame — начать партию\n"
        "/vote 1-4 — проголосовать\n"
        "/status — состояние комнаты\n"
        "/rules — правила"
    )


def main():
    if not TOKEN:
        raise RuntimeError(
            "Не найден BOT_TOKEN! Добавь его в Secrets Replit."
        )

    app = Application.builder().token(TOKEN).build()

    app.add_handler(CommandHandler("start", start))
    app.add_handler(CommandHandler("newgame", newgame))
    app.add_handler(CommandHandler("join", join))
    app.add_handler(CommandHandler("startgame", startgame))
    app.add_handler(CommandHandler("vote", vote))
    app.add_handler(CommandHandler("status", status))
    app.add_handler(CommandHandler("rules", rules))
    app.add_handler(CommandHandler("help", help_command))

    print("GRAN GAME BOT запущен!")

    app.run_polling()


if __name__ == "__main__":
    main()
