# Logic Flowcharts

## Introduction

This page describes the workflow and business logic of the Telegram Real Estate Smart Bot System.

The flowcharts explain how users interact with the system, how leads are collected, and how administrators manage customer information.

---

# 1. User Property Browsing Flow

## Process Flow

```text
Start
  ↓
User Opens Telegram Bot
  ↓
/start Command
  ↓
Display Main Menu
  ↓
Select Property Category
  ↓
View Available Properties
  ↓
Select Property
  ↓
View Property Details
  ↓
Choose Payment Method
  ↓
Continue to Registration
  ↓
End
```

---

# 2. Lead Collection Flow

## Process Flow

```text
User Selects Property
          ↓
System Requests Name
          ↓
User Enters Name
          ↓
System Requests Phone Number
          ↓
User Enters Phone Number
          ↓
System Requests Address
          ↓
User Enters Address
          ↓
System Requests Visit Date
          ↓
User Enters Visit Date
          ↓
Save Lead Information
          ↓
Generate Lead Record
          ↓
Notify Administrator
          ↓
End
```

---

# 3. Deposit Payment Flow

## Process Flow

```text
Lead Information Submitted
            ↓
Display Deposit Option
            ↓
Pay Deposit?
       ↙        ↘
     Yes        No
      ↓          ↓
Show KHQR      Skip Deposit
      ↓          ↓
Payment       Lead Saved
Confirmation     ↓
      ↓          ↓
Lead Saved ←─────
      ↓
Notify Administrator
      ↓
End
```

---

# 4. Admin Management Flow

## Process Flow

```text
Admin Login
      ↓
Enter Password
      ↓
Authentication
      ↓
Admin Dashboard
      ↓
View Leads
      ↓
Select Lead
      ↓
View Details
      ↓
Generate PDF Report
      ↓
Close Lead
      ↓
End
```

---

# 5. PDF Generation Flow

## Process Flow

```text
Lead Selected
      ↓
Generate PDF
      ↓
Collect Lead Data
      ↓
Create Report
      ↓
Save PDF File
      ↓
Download PDF
      ↓
End
```

---

# 6. CSV Export Flow

## Process Flow

```text
Admin Dashboard
      ↓
Select Export CSV
      ↓
Retrieve Lead Records
      ↓
Generate CSV File
      ↓
Download CSV
      ↓
End
```

---

# 7. Broadcast Message Flow

## Process Flow

```text
Admin Dashboard
      ↓
Create Message
      ↓
Retrieve User List
      ↓
Send Message
      ↓
Broadcast Complete
      ↓
End
```

---

# 8. Database Workflow

## Process Flow

```text
User Interaction
        ↓
Telegram Bot
        ↓
Business Logic
        ↓
SQLite Database
        ↓
Users Table
Leads Table
Activity Logs Table
        ↓
Reports and Analytics
```

---

# Summary

The Telegram Real Estate Smart Bot System automates the complete customer journey from property browsing to lead management.

Main workflows include:

- Property Browsing
- Lead Collection
- Deposit Management
- PDF Reporting
- CSV Export
- Broadcast Messaging
- Administrative Management

These workflows help improve customer service efficiency and streamline real estate operations.