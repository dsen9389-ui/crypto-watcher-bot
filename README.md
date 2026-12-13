Crypto Watcher Bot

Overview
Crypto Watcher Bot is a lightweight Telegram bot built with aiogram 3.x and SQLite. It provides real time cryptocurrency price updates, curated daily market news digests, and customizable price alerts without offering financial advice.

Key Features
- Live price tracking for major cryptocurrencies
- Daily market news summaries
- Simple custom price alert setup
- SQLite persistent alert storage

Setup Instructions

Local Installation:
1. Clone or download the source files.
2. Install dependencies:
   pip install -r requirements.txt
3. Create a .env file based on .env.example and set your telegram bot token.
4. Run the bot:
   python main.py

Cloud Deployment Guide:
1. Push code repository to GitHub.
2. Create a new Web Service or Background Worker on Render or Koyeb.
3. Set build command: pip install -r requirements.txt
4. Set start command: python main.py
5. Add environment variable BOT_TOKEN with your Telegram API key.
