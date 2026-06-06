# Admin Guide

## Overview

The Administrator is responsible for managing the Real Estate Smart Bot System, monitoring customer leads, exporting reports, sending broadcasts, and maintaining platform operations.

---

## Administrator Responsibilities

- Monitor customer leads
- Manage lead status
- Export business data
- Send announcements
- Generate PDF reports
- Monitor user activity
- Manage staff access

---

## Access Control

### Admin Role

Administrators have full access to:

- Dashboard
- Lead Management
- PDF Reports
- CSV Export
- Broadcast Messaging
- Activity Logs

---

## Admin Login

Administrators can access the system using:

### Environment Variable

```env
ADMIN_IDS=123456789
```

### Password Authentication

```env
ADMIN_PASSWORD=1234
```

---

## Dashboard

The Admin Dashboard provides:

### Statistics

- Total Users
- Total Leads
- New Leads
- Closed Leads

### Monitoring

- Customer activity
- Lead status
- Deposit status

---

## Lead Management

### View Leads

Administrators can review:

- Lead ID
- Customer Name
- Phone Number
- Property Selection
- Payment Method
- Deposit Status
- Visit Date

### Lead Status

Available statuses:

```text
new
closed
```

### Close Lead

Once customer follow-up is completed:

```text
Status = closed
```

---

## PDF Reports

### Generate Reports

Each lead can be converted into a PDF report.

Contents include:

- Customer Information
- Property Information
- Payment Method
- Deposit Status
- Visit Schedule

---

## CSV Export

### Export All Leads

Command:

```bash
/export
```

Exported information includes:

- Customer Name
- Phone Number
- Property Name
- Payment Type
- Deposit Status
- Lead Status

---

## Broadcast Messaging

### Send Announcement

Command:

```bash
/broadcast Your message
```

Example:

```bash
/broadcast New promotion available this week.
```

The system sends the message to all registered users.

---

## Deposit Management

Deposit statuses:

```text
Paid
Unpaid
Skipped
```

Administrators should verify deposits before confirming reservations.

---

## Activity Logs

The system records:

- Lead Creation
- PDF Generation
- CSV Export
- Broadcast Messages
- Status Updates

---

## Security Guidelines

### Protect Admin Accounts

Only authorized Telegram IDs should be added:

```env
ADMIN_IDS=
```

### Use Strong Passwords

Example:

```env
ADMIN_PASSWORD=StrongPassword2026
```

---

## Backup Procedure

Backup the following files regularly:

```text
real_estate_leads.db
lead_pdfs/
.env
```

Recommended schedule:

- Daily Backup
- Weekly Archive
- Monthly Full Backup

---

## Troubleshooting

### Bot Not Responding

1. Verify Telegram Bot Token
2. Check server status
3. Restart application

```bash
python bot.py
```

### Database Issue

1. Restore backup
2. Restart service

### Token Compromised

1. Open BotFather
2. Revoke Token
3. Generate New Token
4. Update .env
5. Restart Bot

---

## Administrator Checklist

### Daily

- Review new leads
- Check deposits
- Follow customer requests
- Monitor logs

### Weekly

- Export lead data
- Verify backups
- Review staff activities

### Monthly

- Generate reports
- Audit system security
- Update documentation

---

## Version Information

Project: Real Estate Smart Bot System

Role: Administrator

Access Level: Full Access

Version: 1.0