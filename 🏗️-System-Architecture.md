# System Architecture

## Architecture Overview

The system follows a client-server architecture.

Customer
↓
Telegram Application
↓
Telegram Bot API
↓
Python Application
↓
SQLite Database

## Components

### User Layer

- Telegram Users
- Staff
- Administrators

### Application Layer

- Telegram Bot
- Business Logic
- Lead Management Module
- Payment Module

### Data Layer

- SQLite Database
- PDF Storage
- CSV Export Files

# Database ERD & Schema

## Users Table

| Field | Type |
|---------|---------|
| telegram_id | INTEGER |
| telegram_name | TEXT |
| username | TEXT |
| role | TEXT |
| phone | TEXT |
| address | TEXT |

---

## Leads Table

| Field | Type |
|---------|---------|
| id | INTEGER |
| telegram_id | INTEGER |
| customer_name | TEXT |
| phone | TEXT |
| property_name | TEXT |
| property_price | TEXT |
| payment_type | TEXT |
| visit_date | TEXT |
| deposit_status | TEXT |

---

## Activity Logs Table

| Field | Type |
|---------|---------|
| id | INTEGER |
| telegram_id | INTEGER |
| action | TEXT |
| detail | TEXT |
| created_at | TEXT |