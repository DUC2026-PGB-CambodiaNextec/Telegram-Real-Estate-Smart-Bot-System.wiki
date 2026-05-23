# 🗄️ Database ERD & Schema

## 📌 Database Overview

The system uses SQLite Database.

---

## 🧩 Main Tables

### Users Table

| Field | Type |
|------|------|
| id | INTEGER |
| name | TEXT |
| phone | TEXT |
| telegram_id | TEXT |

---

### Properties Table

| Field | Type |
|------|------|
| id | INTEGER |
| property_name | TEXT |
| price | TEXT |
| location | TEXT |

---

### Visits Table

| Field | Type |
|------|------|
| id | INTEGER |
| user_id | INTEGER |
| property_id | INTEGER |
| visit_date | TEXT |

---

## 🔗 Relationships

- One user can request many visits
- One property can receive many requests

---

## 📊 ERD Description

Users → Visits → Properties