# Telegram Real Estate Smart Bot System

## Introduction

Telegram Real Estate Smart Bot System is an automated platform developed to assist users in browsing real estate properties, submitting inquiries, booking property visits, and communicating with staff through Telegram.

The system is designed to improve customer engagement, simplify lead management, and provide real-time communication between customers and property administrators.

---

## Main Objectives

- Property browsing
- Lead collection
- Customer support
- Visit scheduling
- Deposit booking management
- Administrative reporting
- Broadcast communication

---

## Technologies Used

- Python
- Telegram Bot API
- SQLite Database
- ReportLab PDF Generator
- CSV Export
- GitHub

---

## Documentation

- Project Overview
- System Architecture
- User Guide
- Database Design
- API Documentation
- Installation Guide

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
