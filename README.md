# 🤖 Beko Home Bot — Bale Messenger Store Bot

> A full-featured e-commerce bot on the Bale messaging platform for a Beko home appliance retailer.

📲 **Live bot:** [@bekohomebot](https://ble.ir/bekohomebot) on Bale Messenger

---

## Overview

A complete shopping bot built in Python for the Iranian Bale messenger platform. Customers can browse products by category, view specs and prices, add items to cart, and pay — all without leaving the chat.

---

## Features

### 🛒 Customer Side
- Interactive menu with 8 product categories (refrigerators, washing machines, dishwashers, AC units, small appliances, built-in appliances, spare parts, side-by-sides)
- 30+ products with images, descriptions, and real-time stock status
- Shopping cart: add, remove, view items
- ZarinPal payment gateway with verification callback
- Order confirmation and receipt

### 🔧 Admin Side
- Admin panel accessible directly through the bot interface
- Add/edit/remove products and categories
- View and manage orders
- Stock management

### ⚙️ Technical
- Async architecture using Python + Balethon library
- SQLite database for persistent storage (products, orders, users, cart)
- Deployed on Linux server with auto-restart and webhook configuration
- Modular codebase: `bot.py`, `database.py`, `keyboards.py`, `zarinpal.py`, `config.py`

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.12 |
| Bot Framework | Balethon (Bale Messenger SDK) |
| Database | SQLite |
| Payment | ZarinPal |
| Async | aiohttp, asyncio |
| Server | Linux (webhook mode) |

---

## Architecture

```
beko-bale-bot/
├── bot.py           # Main bot logic, message handlers
├── database.py      # SQLite ORM-style database layer
├── keyboards.py     # Reusable inline & reply keyboards
├── zarinpal.py      # ZarinPal payment integration
├── config.py        # Token, admin ID, paths (not public)
└── add_sample_data.py
```

---

## Setup (for reference)

```bash
# Install dependencies
pip install balethon aiohttp

# Configure
cp config.example.py config.py
# Fill in your API_TOKEN, ADMIN_ID, ZARINPAL_MERCHANT

# Run
python bot.py
```

---

## Notes

This is a **client project** — source code is kept private. This repository documents the architecture and features.

For inquiries: [ghazaleh.ghasemzadehll@gmail.com](mailto:ghazaleh.ghasemzadehll@gmail.com)
