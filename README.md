# 🏫 School Monitoring Bot (Telegram SaaS)

Maktab o'qituvchilari va adminlari uchun professional Telegram bot.

## ⚙️ O'rnatish

```bash
# 1. Reponi klonlash
git clone https://github.com/NURIDDIN28/telegram_bot.git
cd telegram_bot

# 2. Kutubxonalarni o'rnatish
pip install -r requirements.txt

# 3. .env faylini yaratish
# .env.example dan nusxa oling va to'ldiring
cp .env.example .env

# 4. Botni ishga tushirish
python main.py
```

## 🔑 .env sozlamalari

| O'zgaruvchi | Tavsifi |
|---|---|
| `BOT_TOKEN` | BotFather dan olingan token |
| `OWNER_ID` | Bot egasining Telegram ID raqami |

## 📋 Funksiyalar

- ✅ O'qituvchilarni tasdiqlash tizimi
- 📅 Dars jadvali boshqaruvi (CRUD)
- 📊 Baho nazorati va eslatmalar
- 📂 Excel import/export
- 📢 Ommaviy xabarnoma (Broadcast)
- 📈 Vizual statistika (Matplotlib)
- 🔒 Majburiy kanal obunasi
- 💓 Auto-restart va Keep-alive

## 🛠 Texnologiyalar

- Python 3.11+
- aiogram 3.x
- SQLite3
- APScheduler
- Pandas & Openpyxl
- Matplotlib

## 👨‍💻 Muallif

**Malikov Nuriddin**
