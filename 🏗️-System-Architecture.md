# 🏗️ System Architecture

## 📌 System Flow

The Telegram Real Estate Smart Bot System follows this process:

User → Telegram Bot → Python Application → Database

---

## 🔄 Conversation Flowcharts

### Step 1
User starts bot using `/start`

### Step 2
Bot displays menu:
- Browse Property
- Contact Admin
- View Prices
- Book Visit

### Step 3
User selects category

### Step 4
Bot shows property information

### Step 5
User submits request

### Step 6
System stores data in SQLite database

---

## ⚙️ Components

### Telegram API
Handles communication with users.

### Python Backend
Processes bot logic.

### SQLite Database
Stores user and property information.

### Hosting Service
Keeps the bot online 24/7.