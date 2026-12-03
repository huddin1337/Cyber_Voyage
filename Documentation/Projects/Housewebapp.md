
# 🏠 Household Management Portal
**Project Overview & Documentation**

---

## 📋 Table of Contents
- [1. Project Introduction](#1-project-introduction)
- [2. Hosting & Accessibility](#2-hosting--accessibility)
- [3. Overall Project Objectives](#3-overall-project-objectives)
- [4. Current Application Functionality](#4-current-application-functionality)
  - [4.1 Login & User Management](#41-login--user-management)
  - [4.2 User Activity & Accountability](#42-user-activity--accountability)
  - [4.3 Login Interface Previews](#43-login-interface-previews)
- [5. Future Application Development](#5-future-application-development)
- [6. Long-Term Vision](#6-long-term-vision)

---

## 1. Project Introduction

The **Household Management Portal** is a centralized web application designed to help organize, manage, and maintain the everyday operations of the household. 

The goal of this project is to bring the various responsibilities, activities, functions, and organizational needs of the home into one centralized location. Rather than relying on scattered notes, messages, reminders, spreadsheets, or individual applications, this platform provides a single hub where household members can access information, coordinate responsibilities, track activities, and manage the upkeep of the home.

> **Core Mission:** Establish a more organized, transparent, and manageable household environment where responsibilities are clearly defined, activities are tracked, and important household information is readily accessible to everyone living within the home.

---

## 2. Hosting & Accessibility

The Household Management Portal is hosted locally on a **Raspberry Pi Zero 2 W**, which operates as the dedicated server for the application. The system is built to run continuously (`24/7`), providing household members with instant access through a standard web browser on any device connected to the internal home network.

### 🔒 Privacy & Local Control
A primary design consideration for this project is privacy and complete local control. The application remains **100% internal** to the household network, with no public internet exposure or external availability.

* **LAN-Only Access:** Accessible exclusively to devices connected to the household's internal network.
* **Local Data Storage:** All household information and application data are stored and maintained locally on the device.
* **Zero External Dependencies:** Eliminates the need for third-party cloud hosting services or publicly accessible web servers.
* **Cross-Device Compatibility:** Accessible from computers, tablets, and mobile phones within the home.
* **Data Ownership:** The household retains full control over its information and how that data is organized and maintained.

---

## 3. Overall Project Objectives

The primary objective is to develop a comprehensive platform that gradually incorporates the different aspects of maintaining and operating a home. Rather than attempting to implement every function immediately, the application is built to scale modularly around six core principles:

| Principle | Description |
| :--- | :--- |
| **🎯 Centralization** | Bring household information, responsibilities, and tools together into one accessible platform. |
| **🗂️ Organization** | Establish a clear structure for managing household activities, tasks, schedules, and records. |
| **✅ Accountability** | Maintain visibility into who is responsible for specific activities and who modifies household data. |
| **🔍 Transparency** | Allow household members to easily view ongoing responsibilities, completed tasks, and home status. |
| **📱 Accessibility** | Provide a responsive, intuitive interface accessible via computers, tablets, and mobile devices. |
| **🧩 Expandability** | Develop the application in independent modules so new household functions can be added as needs evolve. |

---

## 4. Current Application Functionality

### 4.1 Login & User Management
The foundational component of the application is its user authentication and account management system. Rather than using a traditional username-and-password screen, the system features a streamlined, household-oriented interface.

#### Account Creation
Household members can create individual profiles within the application. Each account includes:
* **Display Name:** The member's designated name.
* **Emoji Avatar:** A personalized visual identifier for quick profile recognition.
* **Security PIN:** An individual **4-digit PIN** for quick authentication.
* **Unique Account ID:** A distinct internal identity within the database.

#### Login Process
1. **Profile Selection:** Users select their avatar/profile from the main household login screen.
2. **PIN Authentication:** Users enter their assigned 4-digit PIN using an on-screen numerical keypad.
3. **Session Start:** Upon successful verification, the user is routed to the main household dashboard under their own active session.

---

### 4.2 User Activity & Accountability
To foster transparency and accountability, the system associates platform actions and data modifications with the specific user who performed them. As new modules are introduced, the platform maintains an audit log documenting relevant changes.

| Log Field | Description |
| :--- | :--- |
| **User** | The household member responsible for the action. |
| **Action** | Whether an item was `created`, `modified`, `completed`, or `removed`. |
| **Date** | The calendar date the action occurred. |
| **Time** | The exact timestamp when the action was performed. |
| **Affected Information** | The specific task, record, responsibility, or household item involved. |

> *Example:* If a household member completes an assigned chore, modifies a shared schedule, or updates home maintenance info, the system logs the activity under their account with a full timestamp.

---

### 4.3 Login Interface Previews

| Login Page | Account Creation | User Selection & PIN Entry |
| :---: | :---: | :---: |
| ![Login Page](path/to/login-screenshot.png)<br>*[LOGIN PAGE HERE]* | ![Account Creation](path/to/account-creation.png)<br>*[ ACCOUNT CREATION HERE]* | ![PIN Entry](path/to/pin-entry.png)<br>*[ USER SELECTION AND PIN HERE]* |

---

## 5. Future Application Development

The login and account management system serves as the core foundation of the Household Management Portal. Upcoming development phases will focus on introducing dedicated modules for specific household needs—such as task tracking, shared calendars, inventory, and maintenance logs.

* **Modular Architecture:** Each new section will serve a distinct purpose while integrating seamlessly with the centralized user management and activity-logging systems.
* **Iterative Growth:** Additional features, planned sections, and technical specifications will be documented here as the project evolves.

---

## 6. Long-Term Vision

The long-term vision is to establish the **Household Management Portal** as the primary organizational hub for the home—a unified ecosystem where every feature contributes to the overall maintenance and harmony of the household.

By combining individual user profiles, centralized data, practical home tools, and historical activity tracking on private local hardware, the platform aims to deliver a **centralized, private, and continuously accessible** solution that makes managing everyday home life simpler and more transparent.

---


### Get webapp started
```bash
source .venv/bin/activate

python manage.py runserver 0.0.0.0:8000
```

---
### Setting up startup on boot 
```bash
sudo nano /etc/systemd/system/household-portal.service
```
```bash
[Unit]
Description=Household Portal Django Application
After=network.target

[Service]
User=cheese
Group=cheese
WorkingDirectory=/home/cheese/household-portal
ExecStart=/home/cheese/household-portal/.venv/bin/python manage.py runserver 0.0.0.0:8000
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```
```bash
sudo systemctl daemon-reload
sudo systemctl enable household-portal
sudo systemctl start household-portal
```
```bash
sudo systemctl status household-portal
```







