#!/usr/bin/env python3
"""
🤖 ChatBot Pro — Telegram Activity & Marriage Bot
Features:
  • XP/Level system with 100 levels & ranks
  • Virtual marriages with bonuses
  • Daily bonuses with streak system
  • Gifts, duels, love commands
  • Leaderboards & statistics

Deploy: Railway.app | Set BOT_TOKEN env var
"""

import asyncio
import logging
import math
import os
import random
from datetime import datetime, timedelta
from functools import wraps
from typing import Optional, Tuple

import aiosqlite
from telegram import (
    CallbackQuery,
    InlineKeyboardButton,
    InlineKeyboardMarkup,
    Update,
)
from telegram.constants import ParseMode
from telegram.error import TelegramError
from telegram.ext import (
    Application,
    CallbackQueryHandler,
    CommandHandler,
    ContextTypes,
    MessageHandler,
    filters,
)

# ═══════════════════════════════════════════════════
#                      CONFIG
# ═══════════════════════════════════════════════════

BOT_TOKEN: str = os.getenv("BOT_TOKEN", "")
DB_PATH: str = os.getenv("DB_PATH", "chatbot.db")

# ── XP Settings ──────────────────────────────────
XP_MSG_MIN = 2          # Min XP per message
XP_MSG_MAX = 8          # Max XP per message
XP_COOLDOWN = 60        # Seconds between message XP gains
DAILY_BASE = 150        # Base daily bonus XP
DAILY_STREAK_BONUS = 50 # Extra XP per streak day (max 7 days)
MARRIAGE_XP_BONUS = 15  # % XP bonus when married

# ── Fun Commands ─────────────────────────────────
GIFT_COST = 75          # XP deducted from sender
GIFT_AMOUNT = 100       # XP given to receiver
GIFT_PARTNER_BONUS = 50 # Bonus XP if gifting your partner
GIFT_COOLDOWN_H = 1     # Hours between gifts

LOVE_XP = 15            # XP from /love to stranger
LOVE_PARTNER_XP = 35    # XP from /love to your partner
LOVE_COOLDOWN_M = 30    # Minutes between love sends

DUEL_LEVEL_BONUS = 1    # Added roll points per level

# ── Admin ─────────────────────────────────────────
ADMIN_IDS: list[int] = [int(x) for x in os.getenv("ADMIN_IDS", "").split(",") if x.strip().isdigit()]


# ═══════════════════════════════════════════════════
#                   LEVEL SYSTEM
# ═══════════════════════════════════════════════════

def xp_for_level(n: int) -> int:
    """Total XP needed to reach level n. Formula: 50 × n × (n-1)"""
    return 0 if n <= 1 else 50 * n * (n - 1)


def get_level(xp: int) -> int:
    """Determine level from XP using inverted quadratic formula."""
    if xp <= 0:
        return 1
    n = int((1 + math.sqrt(1 + 8 * xp / 50)) / 2)
    return max(1, min(n, 100))


def get_progress(xp: int) -> Tuple[int, int, int, float]:
    """Returns (level, curr_xp_threshold, next_xp_threshold, progress_0_to_1)"""
    level = get_level(xp)
    curr = xp_for_level(level)
    nxt  = xp_for_level(level + 1) if level < 100 else curr + 1
    pct  = (xp - curr) / max(1, nxt - curr)
    return level, curr, nxt, min(pct, 1.0)


def xp_bar(xp: int, length: int = 12) -> str:
    _, _, _, pct = get_progress(xp)
    filled = round(pct * length)
    return "█" * filled + "░" * (length - filled)


# Level thresholds → rank names
RANKS = [
    (1,   "🌱 Новичок"),
    (5,   "📖 Ученик"),
    (10,  "⚡ Активист"),
    (15,  "🌟 Звезда"),
    (20,  "💎 Знаток"),
    (25,  "🔥 Ветеран"),
    (30,  "👑 Авторитет"),
    (40,  "🏆 Легенда"),
    (50,  "🌙 Мастер"),
    (75,  "🚀 Сенсей"),
    (100, "⚜️ Бог чата"),
]

MILESTONES = {10, 20, 30, 40, 50, 75, 100}


def get_rank(level: int) -> str:
    result = RANKS[0][1]
    for lvl, name in RANKS:
        if level >= lvl:
            result = name
    return result


# ═══════════════════════════════════════════════════
#                    DATABASE
# ═══════════════════════════════════════════════════

logging.basicConfig(
    format="%(asctime)s | %(levelname)s | %(name)s | %(message)s",
    level=logging.INFO,
)
log = logging.getLogger("chatbot")


async def db_init() -> None:
    async with aiosqlite.connect(DB_PATH) as db:
        await db.executescript("""
            CREATE TABLE IF NOT EXISTS users (
                user_id    INTEGER,
                chat_id    INTEGER,
                username   TEXT    DEFAULT '',
                first_name TEXT    DEFAULT '',
                xp         INTEGER DEFAULT 0,
                level      INTEGER DEFAULT 1,
                msgs       INTEGER DEFAULT 0,
                last_xp    TEXT    DEFAULT NULL,
                last_daily TEXT    DEFAULT NULL,
                streak     INTEGER DEFAULT 0,
                last_streak TEXT   DEFAULT NULL,
                PRIMARY KEY (user_id, chat_id)
            );

            CREATE TABLE IF NOT EXISTS marriages (
                id         INTEGER PRIMARY KEY AUTOINCREMENT,
                user1_id   INTEGER NOT NULL,
                user2_id   INTEGER NOT NULL,
                chat_id    INTEGER NOT NULL,
                married_at TEXT    NOT NULL,
                UNIQUE (user1_id, chat_id),
                UNIQUE (user2_id, chat_id)
            );

            CREATE TABLE IF NOT EXISTS proposals (
                proposer_id INTEGER NOT NULL,
                target_id   INTEGER NOT NULL,
                chat_id     INTEGER NOT NULL,
                created_at  TEXT    NOT NULL,
                PRIMARY KEY (proposer_id, chat_id)
            );

            CREATE TABLE IF NOT EXISTS cooldowns (
                user_id   INTEGER NOT NULL,
                chat_id   INTEGER NOT NULL,
                type      TEXT    NOT NULL,
                last_used TEXT    NOT NULL,
                PRIMARY KEY (user_id, chat_id, type)
            );
        """)
        await db.commit()
    log.info("Database initialised at %s", DB_PATH)


async def db_ensure_user(uid: int, cid: int, username: str, first_name: str) -> None:
    async with aiosqlite.connect(DB_PATH) as db:
        await db.execute(
            """
            INSERT INTO users (user_id, chat_id, username, first_name)
            VALUES (?, ?, ?, ?)
            ON CONFLICT(user_id, chat_id) DO UPDATE SET
                username   = excluded.username,
                first_name = excluded.first_name
            """,
            (uid, cid, username or "", first_name or ""),
        )
        await db.commit()


async def db_get_user(uid: int, cid: int) -> Optional[dict]:
    async with aiosqlite.connect(DB_PATH) as db:
        db.row_factory = aiosqlite.Row
        async with db.execute(
            "SELECT * FROM users WHERE user_id=? AND chat_id=?", (uid, cid)
        ) as cur:
            row = await cur.fetchone()
            return dict(row) if row else None


async def db_add_xp(uid: int, cid: int, amount: int) -> Tuple[int, int, bool]:
    """Returns (old_xp, new_xp, leveled_up)."""
    user = await db_get_user(uid, cid)
    if not user:
        return 0, 0, False
    old_xp = user["xp"]
    new_xp = old_xp + amount
    old_lvl = get_level(old_xp)
    new_lvl = get_level(new_xp)
    async with aiosqlite.connect(DB_PATH) as db:
        await db.execute(
            "UPDATE users SET xp=?, level=?, last_xp=? WHERE user_id=? AND chat_id=?",
            (new_xp, new_lvl, _now(), uid, cid),
        )
        await db.commit()
    return old_xp, new_xp, new_lvl > old_lvl


async def db_deduct_xp(uid: int, cid: int, amount: int) -> bool:
    """Returns False if insufficient XP."""
    user = await db_get_user(uid, cid)
    if not user or user["xp"] < amount:
        return False
    async with aiosqlite.connect(DB_PATH) as db:
        await db.execute(
            "UPDATE users SET xp=xp-? WHERE user_id=? AND chat_id=?",
            (amount, uid, cid),
        )
        await db.commit()
    return True


async def db_bump_msgs(uid: int, cid: int) -> None:
    async with aiosqlite.connect(DB_PATH) as db:
        await db.execute(
            "UPDATE users SET msgs=msgs+1 WHERE user_id=? AND chat_id=?", (uid, cid)
        )
        await db.commit()


async def db_can_earn_xp(uid: int, cid: int) -> bool:
    user = await db_get_user(uid, cid)
    if not user or not user["last_xp"]:
        return True
    elapsed = (datetime.now() - datetime.fromisoformat(user["last_xp"])).total_seconds()
    return elapsed >= XP_COOLDOWN


# ── Marriages ─────────────────────────────────────

async def db_get_marriage(uid: int, cid: int) -> Optional[dict]:
    async with aiosqlite.connect(DB_PATH) as db:
        db.row_factory = aiosqlite.Row
        async with db.execute(
            "SELECT * FROM marriages WHERE (user1_id=? OR user2_id=?) AND chat_id=?",
            (uid, uid, cid),
        ) as cur:
            row = await cur.fetchone()
            return dict(row) if row else None


async def db_get_proposal_to(target_id: int, cid: int) -> Optional[dict]:
    async with aiosqlite.connect(DB_PATH) as db:
        db.row_factory = aiosqlite.Row
        async with db.execute(
            "SELECT * FROM proposals WHERE target_id=? AND chat_id=?", (target_id, cid)
        ) as cur:
            row = await cur.fetchone()
            return dict(row) if row else None


async def db_create_marriage(uid1: int, uid2: int, cid: int) -> None:
    async with aiosqlite.connect(DB_PATH) as db:
        await db.execute(
            "INSERT INTO marriages (user1_id,user2_id,chat_id,married_at) VALUES(?,?,?,?)",
            (uid1, uid2, cid, _now()),
        )
        await db.execute(
            "DELETE FROM proposals WHERE chat_id=? AND (proposer_id IN(?,?) OR target_id IN(?,?))",
            (cid, uid1, uid2, uid1, uid2),
        )
        await db.commit()


async def db_delete_marriage(mid: int) -> None:
    async with aiosqlite.connect(DB_PATH) as db:
        await db.execute("DELETE FROM marriages WHERE id=?", (mid,))
        await db.commit()


async def db_all_marriages(cid: int) -> list:
    async with aiosqlite.connect(DB_PATH) as db:
        db.row_factory = aiosqlite.Row
        async with db.execute(
            "SELECT * FROM marriages WHERE chat_id=? ORDER BY married_at DESC", (cid,)
        ) as cur:
            return [dict(r) for r in await cur.fetchall()]


# ── Cooldowns ─────────────────────────────────────

async def db_check_cooldown(uid: int, cid: int, kind: str, seconds: int) -> Tuple[bool, int]:
    """Returns (can_use, seconds_remaining)."""
    async with aiosqlite.connect(DB_PATH) as db:
        async with db.execute(
            "SELECT last_used FROM cooldowns WHERE user_id=? AND chat_id=? AND type=?",
            (uid, cid, kind),
        ) as cur:
            row = await cur.fetchone()
    if not row:
        return True, 0
    elapsed = (datetime.now() - datetime.fromisoformat(row[0])).total_seconds()
    remaining = max(0, seconds - int(elapsed))
    return remaining == 0, remaining


async def db_set_cooldown(uid: int, cid: int, kind: str) -> None:
    async with aiosqlite.connect(DB_PATH) as db:
        await db.execute(
            """
            INSERT INTO cooldowns(user_id,chat_id,type,last_used) VALUES(?,?,?,?)
            ON CONFLICT(user_id,chat_id,type) DO UPDATE SET last_used=excluded.last_used
            """,
            (uid, cid, kind, _now()),
        )
        await db.commit()


# ── Leaderboard ───────────────────────────────────

async def db_top_users(cid: int, limit: int = 10) -> list:
    async with aiosqlite.connect(DB_PATH) as db:
        db.row_factory = aiosqlite.Row
        async with db.execute(
            "SELECT * FROM users WHERE chat_id=? ORDER BY xp DESC LIMIT ?", (cid, limit)
        ) as cur:
            return [dict(r) for r in await cur.fetchall()]


async def db_get_rank_pos(uid: int, cid: int) -> int:
    async with aiosqlite.connect(DB_PATH) as db:
        async with db.execute(
            """
            SELECT COUNT(*)+1 FROM users
            WHERE chat_id=? AND xp > (SELECT xp FROM users WHERE user_id=? AND chat_id=?)
            """,
            (cid, uid, cid),
        ) as cur:
            row = await cur.fetchone()
            return row[0] if row else 1


async def db_count_users(cid: int) -> int:
    async with aiosqlite.connect(DB_PATH) as db:
        async with db.execute("SELECT COUNT(*) FROM users WHERE chat_id=?", (cid,)) as cur:
            return (await cur.fetchone())[0]


async def db_count_marriages(cid: int) -> int:
    async with aiosqlite.connect(DB_PATH) as db:
        async with db.execute("SELECT COUNT(*) FROM marriages WHERE chat_id=?", (cid,)) as cur:
            return (await cur.fetchone())[0]


async def db_total_msgs(cid: int) -> int:
    async with aiosqlite.connect(DB_PATH) as db:
        async with db.execute("SELECT SUM(msgs) FROM users WHERE chat_id=?", (cid,)) as cur:
            row = await cur.fetchone()
            return row[0] or 0


async def db_find_user_by_username(username: str, cid: int) -> Optional[dict]:
    async with aiosqlite.connect(DB_PATH) as db:
        db.row_factory = aiosqlite.Row
        async with db.execute(
            "SELECT * FROM users WHERE LOWER(username)=? AND chat_id=?",
            (username.lower(), cid),
        ) as cur:
            row = await cur.fetchone()
            return dict(row) if row else None


# ═══════════════════════════════════════════════════
#                    HELPERS
# ═══════════════════════════════════════════════════

def _now() -> str:
    return datetime.now().isoformat()


def mention(uid: int, name: str) -> str:
    safe = str(name).replace("<", "&lt;").replace(">", "&gt;").replace("&", "&amp;")
    return f'<a href="tg://user?id={uid}">{safe}</a>'


def fmt(n: int) -> str:
    if n >= 1_000_000:
        return f"{n / 1_000_000:.1f}M"
    if n >= 10_000:
        return f"{n / 1_000:.1f}K"
    return f"{n:,}".replace(",", " ")


def days_ago(dt_str: str) -> int:
    return (datetime.now() - datetime.fromisoformat(dt_str)).days


def partner_id(marriage: dict, uid: int) -> int:
    return marriage["user2_id"] if marriage["user1_id"] == uid else marriage["user1_id"]


def fmt_cooldown(seconds: int) -> str:
    h, m, s = seconds // 3600, (seconds % 3600) // 60, seconds % 60
    if h:
        return f"{h}ч {m}м"
    if m:
        return f"{m}м {s}с"
    return f"{s}с"


MEDALS = ["🥇", "🥈", "🥉", "4️⃣", "5️⃣", "6️⃣", "7️⃣", "8️⃣", "9️⃣", "🔟"]


def only_groups(func):
    """Decorator: restrict command to group chats."""
    @wraps(func)
    async def wrapper(update: Update, context: ContextTypes.DEFAULT_TYPE):
        if update.effective_chat.type == "private":
            await update.message.reply_text(
                "❌ Эта команда работает только в групповых чатах.\n"
                "Добавь меня в группу!"
            )
            return
        return await func(update, context)
    return wrapper


def is_admin(uid: int) -> bool:
    return uid in ADMIN_IDS


# ═══════════════════════════════════════════════════
#                BASE COMMANDS
# ═══════════════════════════════════════════════════

async def cmd_start(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    if update.effective_chat.type == "private":
        text = (
            "👋 <b>Привет! Я ChatBot Pro</b>\n\n"
            "Оживляю чаты системой активности!\n\n"
            "🎯 <b>Что умею:</b>\n"
            "• ⭐ XP и 100 уровней\n"
            "• 💒 Виртуальные браки\n"
            "• 🏆 Рейтинги активности\n"
            "• 🎁 Подарки, дуэли, любовь\n"
            "• 📅 Ежедневные бонусы + стрики\n\n"
            "📌 Добавь меня в группу → /help"
        )
    else:
        u = update.effective_user
        await db_ensure_user(u.id, update.effective_chat.id, u.username or "", u.first_name)
        text = (
            f"👋 Привет, {mention(u.id, u.first_name)}!\n\n"
            "Уже готов к работе 🚀\n"
            "Пиши сообщения → зарабатывай XP → расти в уровне!\n\n"
            "💒 /marry — найди свою пару\n"
            "📊 /top — рейтинг активных\n"
            "ℹ️ /help — все команды"
        )
    await update.message.reply_text(text, parse_mode=ParseMode.HTML)


async def cmd_help(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    text = (
        "📖 <b>ChatBot Pro — Команды</b>\n\n"

        "<b>👤 Профиль &amp; Активность</b>\n"
        "/profile — профиль и статистика\n"
        "/level — уровень, XP и прогресс\n"
        "/rank — твоя позиция в рейтинге\n"
        "/top — топ-10 активных участников\n"
        "/stats — общая статистика чата\n"
        "/daily — забрать ежедневный бонус 🎁\n"
        "/bonus — статус всех бонусов\n\n"

        "<b>💒 Виртуальные браки</b>\n"
        "/marry — сделать предложение (ответ/@ упоминание)\n"
        "/accept — принять предложение\n"
        "/reject — отклонить предложение\n"
        "/divorce — развестись\n"
        "/marriage — информация о вашем браке\n"
        "/marriages — все пары в чате\n"
        "/anniversary — сколько дней вместе\n\n"

        "<b>🎮 Активности</b>\n"
        "/gift — подарить XP (ответь на сообщение)\n"
        "/duel — XP-дуэль (ответь на сообщение)\n"
        "/love — послать любовь ❤️ (ответь)\n\n"

        f"<b>ℹ️ Механика</b>\n"
        f"• Сообщения: {XP_MSG_MIN}–{XP_MSG_MAX} XP (кулдаун {XP_COOLDOWN}с)\n"
        f"• Брак даёт +{MARRIAGE_XP_BONUS}% XP за каждое сообщение\n"
        f"• Ежедневный бонус: {DAILY_BASE} XP + {DAILY_STREAK_BONUS} XP/день стрика\n"
        f"• Максимальный стрик: 7 дней"
    )
    await update.message.reply_text(text, parse_mode=ParseMode.HTML)


# ═══════════════════════════════════════════════════
#            PROFILE & LEVELING COMMANDS
# ═══════════════════════════════════════════════════

@only_groups
async def cmd_profile(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    # Reply → show that user's profile; else show own
    if (
        update.message.reply_to_message
        and not update.message.reply_to_message.from_user.is_bot
    ):
        target = update.message.reply_to_message.from_user
    else:
        target = update.effective_user

    cid = update.effective_chat.id
    await db_ensure_user(target.id, cid, target.username or "", target.first_name)
    u = await db_get_user(target.id, cid)
    if not u:
        await update.message.reply_text("❌ Пользователь не найден")
        return

    xp = u["xp"]
    lvl, c_xp, n_xp, pct = get_progress(xp)
    bar = xp_bar(xp)
    rank_name = get_rank(lvl)
    pos = await db_get_rank_pos(target.id, cid)

    # Marriage line
    m = await db_get_marriage(target.id, cid)
    if m:
        pid = partner_id(m, target.id)
        pu = await db_get_user(pid, cid)
        pname = pu["first_name"] if pu else "Партнёр"
        d = days_ago(m["married_at"])
        m_line = f"💍 {mention(pid, pname)} · {d} дн."
    else:
        m_line = "💔 Свободен(а)"

    streak = u.get("streak") or 0
    uname = f" @{u['username']}" if u["username"] else ""

    text = (
        f"👤 <b>{mention(target.id, u['first_name'])}</b>{uname}\n\n"
        f"🏅 Уровень: <b>{lvl}</b> — {rank_name}\n"
        f"⭐ XP: <b>{fmt(xp)}</b> / {fmt(n_xp)}\n"
        f"📊 [{bar}] {int(pct * 100)}%\n\n"
        f"💬 Сообщений: <b>{fmt(u['msgs'])}</b>\n"
        f"🏆 Место: <b>#{pos}</b>\n"
        f"🔥 Стрик: <b>{streak} дн.</b>\n\n"
        f"{m_line}"
    )
    await update.message.reply_text(text, parse_mode=ParseMode.HTML)


@only_groups
async def cmd_level(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    u_obj = update.effective_user
    cid = update.effective_chat.id
    await db_ensure_user(u_obj.id, cid, u_obj.username or "", u_obj.first_name)
    u = await db_get_user(u_obj.id, cid)

    xp = u["xp"]
    lvl, c_xp, n_xp, pct = get_progress(xp)
    bar = xp_bar(xp, 15)
    rank_name = get_rank(lvl)
    to_next = n_xp - xp

    text = (
        f"⭐ <b>Уровень: {mention(u_obj.id, u_obj.first_name)}</b>\n\n"
        f"🏅 Ур. <b>{lvl}</b> / 100 — {rank_name}\n\n"
        f"📊 [{bar}]\n"
        f"├ Накоплено: {fmt(xp)} XP\n"
        f"├ Текущий порог: {fmt(c_xp)}\n"
        f"├ Следующий: {fmt(n_xp)}\n"
        f"└ До ур. {lvl + 1}: <b>{fmt(to_next)} XP</b>"
    )
    await update.message.reply_text(text, parse_mode=ParseMode.HTML)


@only_groups
async def cmd_rank(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    u_obj = update.effective_user
    cid = update.effective_chat.id
    await db_ensure_user(u_obj.id, cid, u_obj.username or "", u_obj.first_name)

    u = await db_get_user(u_obj.id, cid)
    pos = await db_get_rank_pos(u_obj.id, cid)
    total = await db_count_users(cid)
    lvl = get_level(u["xp"])
    rank_name = get_rank(lvl)

    pct_top = round((1 - (pos - 1) / max(1, total)) * 100)

    text = (
        f"🏆 <b>Рейтинг: {mention(u_obj.id, u_obj.first_name)}</b>\n\n"
        f"🥇 Позиция: <b>#{pos}</b> из {total}\n"
        f"📈 Топ {100 - pct_top}% участников\n"
        f"🏅 Уровень: <b>{lvl}</b> — {rank_name}\n"
        f"⭐ XP: <b>{fmt(u['xp'])}</b>"
    )
    await update.message.reply_text(text, parse_mode=ParseMode.HTML)


@only_groups
async def cmd_top(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    cid = update.effective_chat.id
    users = await db_top_users(cid, 10)
    if not users:
        await update.message.reply_text("😴 Пока нет активных участников")
        return

    lines = ["🏆 <b>Топ-10 активных участников</b>\n"]
    for i, u in enumerate(users):
        married = "💍" if await db_get_marriage(u["user_id"], cid) else "  "
        lvl = get_level(u["xp"])
        rank_name = get_rank(lvl)
        medal = MEDALS[i] if i < len(MEDALS) else f"{i + 1}."
        lines.append(
            f"{medal} {married} {mention(u['user_id'], u['first_name'])}\n"
            f"     └ Ур.<b>{lvl}</b> · {fmt(u['xp'])} XP · {fmt(u['msgs'])} сообщ."
        )

    await update.message.reply_text("\n".join(lines), parse_mode=ParseMode.HTML)


@only_groups
async def cmd_stats(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    cid = update.effective_chat.id
    chat = update.effective_chat

    total_users = await db_count_users(cid)
    total_marriages = await db_count_marriages(cid)
    total_msgs = await db_total_msgs(cid)

    # Most active user
    async with aiosqlite.connect(DB_PATH) as db:
        db.row_factory = aiosqlite.Row
        async with db.execute(
            "SELECT * FROM users WHERE chat_id=? ORDER BY xp DESC LIMIT 1", (cid,)
        ) as cur:
            top = await cur.fetchone()

    top_text = ""
    if top:
        t = dict(top)
        top_text = (
            f"\n\n👑 <b>Самый активный:</b>\n"
            f"{mention(t['user_id'], t['first_name'])} — "
            f"{fmt(t['xp'])} XP (ур. {get_level(t['xp'])})"
        )

    text = (
        f"📊 <b>Статистика чата</b>\n"
        f"💬 {chat.title or 'Этот чат'}\n\n"
        f"👥 Участников: <b>{total_users}</b>\n"
        f"💬 Сообщений: <b>{fmt(total_msgs)}</b>\n"
        f"💒 Браков: <b>{total_marriages}</b>"
        f"{top_text}"
    )
    await update.message.reply_text(text, parse_mode=ParseMode.HTML)


@only_groups
async def cmd_daily(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    u_obj = update.effective_user
    cid = update.effective_chat.id
    await db_ensure_user(u_obj.id, cid, u_obj.username or "", u_obj.first_name)
    u = await db_get_user(u_obj.id, cid)

    now = datetime.now()
    cd_secs = 20 * 3600  # 20 hour cooldown

    if u["last_daily"]:
        elapsed = (now - datetime.fromisoformat(u["last_daily"])).total_seconds()
        if elapsed < cd_secs:
            remaining = int(cd_secs - elapsed)
            await update.message.reply_text(
                f"⏰ Следующий бонус через <b>{fmt_cooldown(remaining)}</b>",
                parse_mode=ParseMode.HTML,
            )
            return

    # Streak logic
    streak = u.get("streak") or 0
    last_streak = u.get("last_streak")

    if last_streak:
        diff = (now.date() - datetime.fromisoformat(last_streak).date()).days
        streak = streak + 1 if diff == 1 else 1
    else:
        streak = 1

    streak_bonus = min(streak - 1, 6) * DAILY_STREAK_BONUS

    # Marriage bonus applied on top
    m = await db_get_marriage(u_obj.id, cid)
    base_xp = DAILY_BASE + streak_bonus
    marriage_bonus = int(base_xp * MARRIAGE_XP_BONUS / 100) if m else 0
    total = base_xp + marriage_bonus

    async with aiosqlite.connect(DB_PATH) as db:
        await db.execute(
            "UPDATE users SET last_daily=?, streak=?, last_streak=? WHERE user_id=? AND chat_id=?",
            (_now(), streak, _now(), u_obj.id, cid),
        )
        await db.commit()

    _, new_xp, leveled_up = await db_add_xp(u_obj.id, cid, total)

    parts = [
        f"🎁 <b>Ежедневный бонус получен!</b>\n",
        f"├ База: +{DAILY_BASE} XP",
    ]
    if streak_bonus:
        parts.append(f"\n├ 🔥 Стрик {streak} дн.: +{streak_bonus} XP")
    if marriage_bonus:
        parts.append(f"\n├ 💍 Бонус брака: +{marriage_bonus} XP")
    parts.append(f"\n└ Итого: <b>+{total} XP</b>")
    parts.append(f"\n\n💰 Всего XP: <b>{fmt(new_xp)}</b>")
    if leveled_up:
        lvl = get_level(new_xp)
        parts.append(f"\n🎉 <b>Новый уровень: {lvl}!</b> {get_rank(lvl)}")

    await update.message.reply_text("".join(parts), parse_mode=ParseMode.HTML)


@only_groups
async def cmd_bonus(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    u_obj = update.effective_user
    cid = update.effective_chat.id
    await db_ensure_user(u_obj.id, cid, u_obj.username or "", u_obj.first_name)
    u = await db_get_user(u_obj.id, cid)

    # Daily
    daily_txt = "✅ Доступен"
    if u["last_daily"]:
        elapsed = (datetime.now() - datetime.fromisoformat(u["last_daily"])).total_seconds()
        rem = int(20 * 3600 - elapsed)
        if rem > 0:
            daily_txt = f"⏰ {fmt_cooldown(rem)}"

    # Gift & love cooldowns
    can_gift, gift_rem = await db_check_cooldown(u_obj.id, cid, "gift", GIFT_COOLDOWN_H * 3600)
    can_love, love_rem = await db_check_cooldown(u_obj.id, cid, "love", LOVE_COOLDOWN_M * 60)
    gift_txt = "✅ Доступен" if can_gift else f"⏰ {fmt_cooldown(gift_rem)}"
    love_txt = "✅ Доступна" if can_love else f"⏰ {fmt_cooldown(love_rem)}"

    m = await db_get_marriage(u_obj.id, cid)
    marry_txt = f"✅ +{MARRIAGE_XP_BONUS}% XP" if m else f"❌ Нет (женись!)"
    streak = u.get("streak") or 0
    s_bonus = min(streak - 1, 6) * DAILY_STREAK_BONUS if streak >= 1 else 0

    text = (
        f"🎁 <b>Бонусы: {mention(u_obj.id, u_obj.first_name)}</b>\n\n"
        f"📅 Ежедневный ({DAILY_BASE} XP): {daily_txt}\n"
        f"🔥 Стрик: {streak} дн. · +{s_bonus} XP\n"
        f"💑 Брак: {marry_txt}\n"
        f"🎀 Подарок (/gift): {gift_txt}\n"
        f"💕 Любовь (/love): {love_txt}\n\n"
        f"💬 Сообщения: {XP_MSG_MIN}–{XP_MSG_MAX} XP (раз в {XP_COOLDOWN}с)\n"
        f"⚔️ Дуэль (/duel): без кулдауна"
    )
    await update.message.reply_text(text, parse_mode=ParseMode.HTML)


# ═══════════════════════════════════════════════════
#             MARRIAGE COMMANDS
# ═══════════════════════════════════════════════════

async def _resolve_target(update: Update, context: ContextTypes.DEFAULT_TYPE, cid: int):
    """Try to resolve target from reply or @username arg."""
    if update.message.reply_to_message:
        t = update.message.reply_to_message.from_user
        if not t.is_bot:
            return t, None

    if context.args:
        username = context.args[0].lstrip("@")
        row = await db_find_user_by_username(username, cid)
        if row:
            class _FakeUser:
                id = row["user_id"]
                first_name = row["first_name"]
                username = row["username"]
                is_bot = False
            return _FakeUser(), None
        return None, f"❌ Пользователь @{username} не найден в этом чате.\nОн должен написать хотя бы одно сообщение."

    return None, "❌ Укажи пользователя:\n• Ответь на его сообщение: /marry\n• Или: /marry @username"


@only_groups
async def cmd_marry(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    proposer = update.effective_user
    cid = update.effective_chat.id

    target, err = await _resolve_target(update, context, cid)
    if err:
        await update.message.reply_text(err)
        return
    if not target:
        await update.message.reply_text(
            "❌ Укажи пользователя:\n• Ответь на его сообщение\n• Или: /marry @username"
        )
        return

    if target.id == proposer.id:
        await update.message.reply_text("💘 Себялюбие — это хорошо, но жениться на себе нельзя!")
        return

    if await db_get_marriage(proposer.id, cid):
        await update.message.reply_text("💍 Ты уже в браке! Сначала /divorce")
        return

    if await db_get_marriage(target.id, cid):
        await update.message.reply_text(
            f"💔 {mention(target.id, target.first_name)} уже в браке!",
            parse_mode=ParseMode.HTML,
        )
        return

    await db_ensure_user(proposer.id, cid, proposer.username or "", proposer.first_name)
    await db_ensure_user(target.id, cid, getattr(target, "username", "") or "", target.first_name)

    # Mutual proposal → instant marriage
    prop = await db_get_proposal_to(proposer.id, cid)
    if prop and prop["proposer_id"] == target.id:
        await db_create_marriage(proposer.id, target.id, cid)
        await update.message.reply_text(
            f"💒 <b>Взаимная любовь — Свадьба!</b>\n\n"
            f"💑 {mention(proposer.id, proposer.first_name)} ❤️ {mention(target.id, target.first_name)}\n\n"
            f"🎊 Поздравляем молодожёнов!\n"
            f"💍 Активирован бонус +{MARRIAGE_XP_BONUS}% XP",
            parse_mode=ParseMode.HTML,
        )
        return

    # Create proposal
    async with aiosqlite.connect(DB_PATH) as db:
        await db.execute(
            "INSERT OR REPLACE INTO proposals(proposer_id,target_id,chat_id,created_at) VALUES(?,?,?,?)",
            (proposer.id, target.id, cid, _now()),
        )
        await db.commit()

    kb = InlineKeyboardMarkup([[
        InlineKeyboardButton("💍 Да, согласен(а)!", callback_data=f"ma:{proposer.id}:{target.id}"),
        InlineKeyboardButton("💔 Нет", callback_data=f"mr:{proposer.id}:{target.id}"),
    ]])

    phrase = random.choice([
        "делает предложение",
        "встаёт на одно колено перед",
        "признаётся в любви к",
        "хочет связать жизнь с",
        "дарит кольцо",
    ])

    await update.message.reply_text(
        f"💌 {mention(proposer.id, proposer.first_name)} {phrase} "
        f"{mention(target.id, target.first_name)}!\n\n"
        f"Примешь предложение?",
        parse_mode=ParseMode.HTML,
        reply_markup=kb,
    )


@only_groups
async def cmd_accept(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    u = update.effective_user
    cid = update.effective_chat.id
    prop = await db_get_proposal_to(u.id, cid)

    if not prop:
        await update.message.reply_text("❌ У тебя нет входящих предложений")
        return
    if await db_get_marriage(u.id, cid) or await db_get_marriage(prop["proposer_id"], cid):
        await update.message.reply_text("❌ Один из вас уже в браке!")
        return

    pu = await db_get_user(prop["proposer_id"], cid)
    pname = pu["first_name"] if pu else "Партнёр"

    await db_create_marriage(prop["proposer_id"], u.id, cid)
    await update.message.reply_text(
        f"💒 <b>Поздравляем с бракосочетанием!</b>\n\n"
        f"💑 {mention(prop['proposer_id'], pname)} ❤️ {mention(u.id, u.first_name)}\n\n"
        f"🎊 Желаем счастья и много XP!\n"
        f"💍 Бонус +{MARRIAGE_XP_BONUS}% XP активирован!",
        parse_mode=ParseMode.HTML,
    )


@only_groups
async def cmd_reject(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    u = update.effective_user
    cid = update.effective_chat.id
    prop = await db_get_proposal_to(u.id, cid)

    if not prop:
        await update.message.reply_text("❌ У тебя нет входящих предложений")
        return

    pu = await db_get_user(prop["proposer_id"], cid)
    pname = pu["first_name"] if pu else "Пользователь"

    async with aiosqlite.connect(DB_PATH) as db:
        await db.execute("DELETE FROM proposals WHERE target_id=? AND chat_id=?", (u.id, cid))
        await db.commit()

    await update.message.reply_text(
        f"💔 {mention(u.id, u.first_name)} отклонил(а) предложение от "
        f"{mention(prop['proposer_id'], pname)}",
        parse_mode=ParseMode.HTML,
    )


@only_groups
async def cmd_divorce(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    u = update.effective_user
    cid = update.effective_chat.id
    m = await db_get_marriage(u.id, cid)

    if not m:
        await update.message.reply_text("💔 Ты не в браке")
        return

    pid = partner_id(m, u.id)
    pu = await db_get_user(pid, cid)
    pname = pu["first_name"] if pu else "Партнёр"
    d = days_ago(m["married_at"])

    await db_delete_marriage(m["id"])
    await update.message.reply_text(
        f"💔 <b>Развод оформлен</b>\n\n"
        f"После <b>{d} дней</b> вместе...\n"
        f"{mention(u.id, u.first_name)} и {mention(pid, pname)} расстались.\n\n"
        f"😢 Бонус +{MARRIAGE_XP_BONUS}% к XP отключён",
        parse_mode=ParseMode.HTML,
    )


@only_groups
async def cmd_marriage(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    u = update.effective_user
    cid = update.effective_chat.id
    await db_ensure_user(u.id, cid, u.username or "", u.first_name)
    m = await db_get_marriage(u.id, cid)

    if not m:
        prop = await db_get_proposal_to(u.id, cid)
        if prop:
            pu = await db_get_user(prop["proposer_id"], cid)
            pname = pu["first_name"] if pu else "Кто-то"
            await update.message.reply_text(
                f"💌 У тебя есть предложение от {mention(prop['proposer_id'], pname)}!\n\n"
                f"💍 /accept — принять\n"
                f"💔 /reject — отклонить",
                parse_mode=ParseMode.HTML,
            )
        else:
            await update.message.reply_text(
                f"💔 Ты не в браке.\n\n"
                f"Используй /marry @username!\n"
                f"💍 Брак даёт +{MARRIAGE_XP_BONUS}% XP"
            )
        return

    pid = partner_id(m, u.id)
    pu = await db_get_user(pid, cid)
    pname = pu["first_name"] if pu else "Партнёр"
    since = datetime.fromisoformat(m["married_at"])
    delta = datetime.now() - since
    d, h = delta.days, delta.seconds // 3600

    text = (
        f"💑 <b>Ваш брак</b>\n\n"
        f"  {mention(u.id, u.first_name)}\n"
        f"  ❤️\n"
        f"  {mention(pid, pname)}\n\n"
        f"⏰ Вместе: <b>{d} дн. {h} ч.</b>\n"
        f"📅 С: <b>{since.strftime('%d.%m.%Y')}</b>\n\n"
        f"🎁 Бонус: <b>+{MARRIAGE_XP_BONUS}% XP</b> за каждое сообщение"
    )
    await update.message.reply_text(text, parse_mode=ParseMode.HTML)


@only_groups
async def cmd_anniversary(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    u = update.effective_user
    cid = update.effective_chat.id
    m = await db_get_marriage(u.id, cid)

    if not m:
        await update.message.reply_text("💔 Ты не в браке")
        return

    pid = partner_id(m, u.id)
    pu = await db_get_user(pid, cid)
    pname = pu["first_name"] if pu else "Партнёр"
    since = datetime.fromisoformat(m["married_at"])
    now = datetime.now()
    total = (now - since).days
    years, months_r, days_r = total // 365, (total % 365) // 30, total % 30

    # Next anniversary
    try:
        nxt = since.replace(year=now.year)
    except ValueError:
        nxt = since.replace(year=now.year, day=28)
    if nxt.date() <= now.date():
        try:
            nxt = nxt.replace(year=now.year + 1)
        except ValueError:
            nxt = nxt.replace(year=now.year + 1, day=28)
    days_left = (nxt.date() - now.date()).days

    text = (
        f"📅 <b>Годовщина брака</b>\n\n"
        f"💑 {mention(u.id, u.first_name)} & {mention(pid, pname)}\n\n"
        f"⏰ Вместе: <b>{years} лет, {months_r} мес., {days_r} дн.</b>\n"
        f"📆 Дата свадьбы: {since.strftime('%d.%m.%Y')}\n\n"
        f"🎂 До годовщины: <b>{days_left} {'день' if days_left == 1 else 'дней'}</b>"
    )
    await update.message.reply_text(text, parse_mode=ParseMode.HTML)


@only_groups
async def cmd_marriages(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    cid = update.effective_chat.id
    all_m = await db_all_marriages(cid)

    if not all_m:
        await update.message.reply_text(
            f"💔 В этом чате пока нет пар.\n"
            f"Используй /marry чтобы найти свою половинку!"
        )
        return

    lines = [f"💑 <b>Пары чата ({len(all_m)})</b>\n"]
    shown = 0
    for m in all_m:
        u1 = await db_get_user(m["user1_id"], cid)
        u2 = await db_get_user(m["user2_id"], cid)
        if not u1 or not u2:
            continue
        d = days_ago(m["married_at"])
        shown += 1
        lines.append(
            f"{shown}. {mention(m['user1_id'], u1['first_name'])} ❤️ "
            f"{mention(m['user2_id'], u2['first_name'])}\n"
            f"   └ {d} дн. вместе"
        )
        if shown >= 15:
            break

    await update.message.reply_text("\n".join(lines), parse_mode=ParseMode.HTML)


# ═══════════════════════════════════════════════════
#              FUN / ACTIVITY COMMANDS
# ═══════════════════════════════════════════════════

@only_groups
async def cmd_gift(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    sender = update.effective_user
    cid = update.effective_chat.id

    if not update.message.reply_to_message or update.message.reply_to_message.from_user.is_bot:
        await update.message.reply_text("❌ Ответь на сообщение получателя!")
        return

    target = update.message.reply_to_message.from_user
    if target.id == sender.id:
        await update.message.reply_text("🎁 Нельзя дарить XP самому себе!")
        return

    await db_ensure_user(sender.id, cid, sender.username or "", sender.first_name)
    await db_ensure_user(target.id, cid, target.username or "", target.first_name)

    su = await db_get_user(sender.id, cid)
    if (su["xp"] or 0) < GIFT_COST:
        await update.message.reply_text(
            f"❌ Не хватает XP!\n"
            f"Нужно: {GIFT_COST} XP · Есть: {su['xp']} XP"
        )
        return

    can, rem = await db_check_cooldown(sender.id, cid, "gift", GIFT_COOLDOWN_H * 3600)
    if not can:
        await update.message.reply_text(f"⏰ Подарок можно отправить через {fmt_cooldown(rem)}")
        return

    if not await db_deduct_xp(sender.id, cid, GIFT_COST):
        await update.message.reply_text("❌ Недостаточно XP")
        return

    m = await db_get_marriage(sender.id, cid)
    bonus = GIFT_PARTNER_BONUS if (m and partner_id(m, sender.id) == target.id) else 0
    total = GIFT_AMOUNT + bonus

    _, new_xp, leveled_up = await db_add_xp(target.id, cid, total)
    await db_set_cooldown(sender.id, cid, "gift")

    parts = [
        f"🎁 {mention(sender.id, sender.first_name)} дарит XP!\n",
        f"→ {mention(target.id, target.first_name)}\n",
        f"⭐ +{total} XP",
    ]
    if bonus:
        parts.append(f"\n💍 Бонус любви: +{bonus} XP")
    if leveled_up:
        parts.append(f"\n🎉 Новый уровень: {get_level(new_xp)}! {get_rank(get_level(new_xp))}")

    await update.message.reply_text("".join(parts), parse_mode=ParseMode.HTML)


@only_groups
async def cmd_duel(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    challenger = update.effective_user
    cid = update.effective_chat.id

    if not update.message.reply_to_message or update.message.reply_to_message.from_user.is_bot:
        await update.message.reply_text("❌ Ответь на сообщение соперника!")
        return

    opponent = update.message.reply_to_message.from_user
    if opponent.id == challenger.id:
        await update.message.reply_text("⚔️ Нельзя вызвать самого себя на дуэль!")
        return

    await db_ensure_user(challenger.id, cid, challenger.username or "", challenger.first_name)
    await db_ensure_user(opponent.id, cid, opponent.username or "", opponent.first_name)

    cu = await db_get_user(challenger.id, cid)
    ou = await db_get_user(opponent.id, cid)

    # Stake = 5% of min XP, capped at 500
    stake = max(10, min((cu["xp"] or 0) // 20, (ou["xp"] or 0) // 20, 500))

    # Rolls influenced by level
    c_roll = random.randint(1, 100) + get_level(cu["xp"]) * DUEL_LEVEL_BONUS
    o_roll = random.randint(1, 100) + get_level(ou["xp"]) * DUEL_LEVEL_BONUS

    if c_roll >= o_roll:
        winner, loser = challenger, opponent
        w_roll, l_roll = c_roll, o_roll
    else:
        winner, loser = opponent, challenger
        w_roll, l_roll = o_roll, c_roll

    await db_deduct_xp(loser.id, cid, stake)
    await db_add_xp(winner.id, cid, stake)

    emojis = ["⚔️", "🗡️", "🔮", "💥", "🎯", "🏹", "🤺"]
    text = (
        f"{random.choice(emojis)} <b>ДУЭЛЬ!</b>\n\n"
        f"🎯 {mention(challenger.id, challenger.first_name)}: <b>{c_roll}</b>\n"
        f"🎯 {mention(opponent.id, opponent.first_name)}: <b>{o_roll}</b>\n\n"
        f"🏆 Победитель: {mention(winner.id, winner.first_name)}\n"
        f"💰 Ставка: <b>±{stake} XP</b>"
    )
    await update.message.reply_text(text, parse_mode=ParseMode.HTML)


@only_groups
async def cmd_love(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    sender = update.effective_user
    cid = update.effective_chat.id

    if not update.message.reply_to_message or update.message.reply_to_message.from_user.is_bot:
        await update.message.reply_text("❌ Ответь на сообщение того, кому хочешь отправить ❤️")
        return

    target = update.message.reply_to_message.from_user
    if target.id == sender.id:
        await update.message.reply_text("💘 Начни любить окружающих, а не только себя!")
        return

    can, rem = await db_check_cooldown(sender.id, cid, "love", LOVE_COOLDOWN_M * 60)
    if not can:
        await update.message.reply_text(f"⏰ Любовь можно слать через {fmt_cooldown(rem)}")
        return

    await db_ensure_user(sender.id, cid, sender.username or "", sender.first_name)
    await db_ensure_user(target.id, cid, target.username or "", target.first_name)

    m = await db_get_marriage(sender.id, cid)
    is_partner = m and partner_id(m, sender.id) == target.id

    xp = LOVE_PARTNER_XP if is_partner else LOVE_XP
    _, new_xp, leveled_up = await db_add_xp(target.id, cid, xp)
    await db_set_cooldown(sender.id, cid, "love")

    actions_normal = [
        "отправляет улыбку 😊",
        "машет рукой 👋",
        "дарит цветочек 🌸",
        "шлёт привет ✨",
    ]
    actions_partner = [
        "целует свою половинку 💋",
        "обнимает любимого(ую) 🤗",
        "дарит красную розу 🌹",
        "нежно берёт за руку 🤝",
    ]
    action = random.choice(actions_partner if is_partner else actions_normal)
    bonus_mark = " 💍 (бонус партнёра)" if is_partner else ""

    parts = [
        f"❤️ {mention(sender.id, sender.first_name)} {action}\n",
        f"→ {mention(target.id, target.first_name)}\n",
        f"⭐ +{xp} XP{bonus_mark}",
    ]
    if leveled_up:
        parts.append(f"\n🎉 Новый уровень: {get_level(new_xp)}!")

    await update.message.reply_text("".join(parts), parse_mode=ParseMode.HTML)


# ═══════════════════════════════════════════════════
#             ADMIN COMMANDS
# ═══════════════════════════════════════════════════

@only_groups
async def cmd_givexp(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    """Admin: /givexp @user 500"""
    if not is_admin(update.effective_user.id):
        # Also allow group admins
        member = await update.effective_chat.get_member(update.effective_user.id)
        if member.status not in ("administrator", "creator"):
            await update.message.reply_text("❌ Только для администраторов")
            return

    cid = update.effective_chat.id

    if not update.message.reply_to_message or not context.args:
        await update.message.reply_text("Использование: /givexp <кол-во> (ответь на сообщение)")
        return

    try:
        amount = int(context.args[0])
    except (ValueError, IndexError):
        await update.message.reply_text("❌ Укажи число: /givexp 500")
        return

    target = update.message.reply_to_message.from_user
    await db_ensure_user(target.id, cid, target.username or "", target.first_name)
    _, new_xp, leveled_up = await db_add_xp(target.id, cid, amount)

    text = (
        f"✅ Выдано <b>{amount} XP</b> → {mention(target.id, target.first_name)}\n"
        f"Итого: {fmt(new_xp)} XP | Ур. {get_level(new_xp)}"
    )
    if leveled_up:
        text += f" 🎉 (новый уровень!)"
    await update.message.reply_text(text, parse_mode=ParseMode.HTML)


@only_groups
async def cmd_resetxp(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    """Admin: /resetxp (reply) — reset a user's XP."""
    member = await update.effective_chat.get_member(update.effective_user.id)
    if member.status not in ("administrator", "creator") and not is_admin(update.effective_user.id):
        await update.message.reply_text("❌ Только для администраторов")
        return

    if not update.message.reply_to_message:
        await update.message.reply_text("Ответь на сообщение пользователя")
        return

    target = update.message.reply_to_message.from_user
    cid = update.effective_chat.id

    async with aiosqlite.connect(DB_PATH) as db:
        await db.execute(
            "UPDATE users SET xp=0, level=1, msgs=0, streak=0 WHERE user_id=? AND chat_id=?",
            (target.id, cid),
        )
        await db.commit()

    await update.message.reply_text(
        f"🔄 XP сброшен для {mention(target.id, target.first_name)}",
        parse_mode=ParseMode.HTML,
    )


# ═══════════════════════════════════════════════════
#              CALLBACK HANDLER
# ═══════════════════════════════════════════════════

async def on_callback(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    query = update.callback_query
    await query.answer()

    data = query.data
    cid = query.message.chat_id
    responder = query.from_user

    if data.startswith("ma:") or data.startswith("mr:"):
        parts = data.split(":")
        action = parts[0]
        proposer_id_int = int(parts[1])
        target_id_int = int(parts[2])

        if responder.id != target_id_int:
            await query.answer("❌ Это предложение адресовано не тебе!", show_alert=True)
            return

        prop = await db_get_proposal_to(target_id_int, cid)
        if not prop or prop["proposer_id"] != proposer_id_int:
            await query.edit_message_text("❌ Предложение уже недействительно")
            return

        pu = await db_get_user(proposer_id_int, cid)
        pname = pu["first_name"] if pu else "Партнёр"

        if action == "ma":
            if await db_get_marriage(proposer_id_int, cid) or await db_get_marriage(target_id_int, cid):
                await query.edit_message_text("❌ Кто-то из вас уже в браке!")
                return
            await db_create_marriage(proposer_id_int, target_id_int, cid)
            await query.edit_message_text(
                f"💒 <b>Свадьба!</b>\n\n"
                f"💑 {mention(proposer_id_int, pname)} ❤️ {mention(target_id_int, responder.first_name)}\n\n"
                f"🎊 Поздравляем молодожёнов!\n"
                f"💍 Бонус +{MARRIAGE_XP_BONUS}% XP активирован!",
                parse_mode=ParseMode.HTML,
            )
        else:
            async with aiosqlite.connect(DB_PATH) as db:
                await db.execute(
                    "DELETE FROM proposals WHERE target_id=? AND chat_id=?",
                    (target_id_int, cid),
                )
                await db.commit()
            await query.edit_message_text(
                f"💔 {mention(target_id_int, responder.first_name)} отклонил(а) "
                f"предложение от {mention(proposer_id_int, pname)}",
                parse_mode=ParseMode.HTML,
            )


# ═══════════════════════════════════════════════════
#              MESSAGE HANDLER (XP gain)
# ═══════════════════════════════════════════════════

async def on_message(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    if not update.message or not update.effective_user:
        return
    if update.effective_chat.type == "private":
        return

    u = update.effective_user
    if u.is_bot:
        return

    cid = update.effective_chat.id
    await db_ensure_user(u.id, cid, u.username or "", u.first_name)
    await db_bump_msgs(u.id, cid)

    if not await db_can_earn_xp(u.id, cid):
        return

    xp = random.randint(XP_MSG_MIN, XP_MSG_MAX)
    m = await db_get_marriage(u.id, cid)
    if m:
        xp = int(xp * (1 + MARRIAGE_XP_BONUS / 100))

    old_xp, new_xp, leveled_up = await db_add_xp(u.id, cid, xp)

    if leveled_up:
        lvl = get_level(new_xp)
        rank_name = get_rank(lvl)
        tpls = [
            f"🎉 {mention(u.id, u.first_name)} достиг <b>{lvl} уровня</b>! {rank_name}",
            f"⬆️ {mention(u.id, u.first_name)} — уровень <b>{lvl}</b>! {rank_name}",
            f"🌟 Новый уровень у {mention(u.id, u.first_name)}: <b>{lvl}</b>! {rank_name}",
        ]
        text = random.choice(tpls)
        if lvl in MILESTONES:
            text += f"\n\n🏆 <b>Особый рубеж!</b> Поздравляем с уровнем {lvl}!"
        try:
            await update.message.reply_text(text, parse_mode=ParseMode.HTML)
        except TelegramError:
            pass


# ═══════════════════════════════════════════════════
#                      MAIN
# ═══════════════════════════════════════════════════

async def on_startup(app: Application) -> None:
    await db_init()
    log.info("ChatBot Pro is online!")


def main() -> None:
    if not BOT_TOKEN:
        log.critical("BOT_TOKEN environment variable is not set!")
        raise SystemExit(1)

    app = (
        Application.builder()
        .token(BOT_TOKEN)
        .post_init(on_startup)
        .build()
    )

    # ── Core ───────────────────────────────────────
    app.add_handler(CommandHandler("start", cmd_start))
    app.add_handler(CommandHandler("help", cmd_help))

    # ── Profile & leveling ─────────────────────────
    app.add_handler(CommandHandler("profile", cmd_profile))
    app.add_handler(CommandHandler("level", cmd_level))
    app.add_handler(CommandHandler("rank", cmd_rank))
    app.add_handler(CommandHandler("top", cmd_top))
    app.add_handler(CommandHandler(["leaderboard", "lb"], cmd_top))
    app.add_handler(CommandHandler("stats", cmd_stats))
    app.add_handler(CommandHandler("daily", cmd_daily))
    app.add_handler(CommandHandler("bonus", cmd_bonus))

    # ── Marriage ───────────────────────────────────
    app.add_handler(CommandHandler("marry", cmd_marry))
    app.add_handler(CommandHandler("accept", cmd_accept))
    app.add_handler(CommandHandler("reject", cmd_reject))
    app.add_handler(CommandHandler("divorce", cmd_divorce))
    app.add_handler(CommandHandler("marriage", cmd_marriage))
    app.add_handler(CommandHandler("marriages", cmd_marriages))
    app.add_handler(CommandHandler("anniversary", cmd_anniversary))

    # ── Fun ────────────────────────────────────────
    app.add_handler(CommandHandler("gift", cmd_gift))
    app.add_handler(CommandHandler("duel", cmd_duel))
    app.add_handler(CommandHandler("love", cmd_love))

    # ── Admin ──────────────────────────────────────
    app.add_handler(CommandHandler("givexp", cmd_givexp))
    app.add_handler(CommandHandler("resetxp", cmd_resetxp))

    # ── Callbacks & messages ───────────────────────
    app.add_handler(CallbackQueryHandler(on_callback))
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, on_message))

    log.info("Starting polling (drop_pending=True)...")
    app.run_polling(drop_pending_updates=True)


if __name__ == "__main__":
    main()
