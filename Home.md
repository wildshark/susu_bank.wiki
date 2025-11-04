-----

## 📄 SUSU Project Wiki Structure

### **1. Home** (`Home.md` - The Landing Page)

```markdown
# Welcome to the SUSU Wiki!

The SUSU Digital Susu Management System is a comprehensive solution designed to modernize and streamline the operations of traditional Rotating Savings and Credit Associations (ROSCAs).

This wiki serves as the central hub for all technical documentation, setup guides, and operational details for developers, administrators (collectors), and future contributors.

## Getting Started

| Audience | Start Here |
| :--- | :--- |
| **New Developers** | [Setup and Installation] |
| **System Administrators** | [Administrator Guide] |
| **Contributors** | [Contribution Guidelines] |
| **Technical Overview** | [Architecture and Database] |

---

## Quick Links

* [Core Features Overview]
* [API Endpoints (Internal)]
* [Troubleshooting and FAQ]
```

### **2. Setup and Installation** (`Setup-and-Installation.md`)

````markdown
# 🛠️ Setup and Installation Guide

This guide details the steps required to set up the SUSU system in a local development environment.

## Prerequisites

Ensure your system meets the following requirements:
* **Web Server:** Apache (or equivalent)
* **PHP:** Version 7.4 or higher
* **Database:** MySQL/MariaDB
* **Dependencies:** Composer (for PHP package management)

## Step 1: Clone the Repository

Clone the project source code using Git:

```bash
git clone [https://github.com/iQuipeDigital/susu-dms.git](https://github.com/iQuipeDigital/susu-dms.git)
cd susu-dms
````

## Step 2: Configure the Database

1.  Create a new MySQL database (e.g., `susu_db`).
2.  Import the initial schema located in `database/schema.sql`.
3.  Update the database connection settings in the configuration file (`config/database.php`).

## Step 3: Install Dependencies (PHP)

Install all required PHP packages using Composer:

```bash
composer install
```

## Step 4: Final Setup

1.  Ensure your Apache virtual host is configured to point to the project's web root (usually the `public/` directory).
2.  Navigate to `http://localhost/` (or your configured URL) in your browser.
3.  The system should redirect you to the collector registration page.

<!-- end list -->

````

### **3. Administrator Guide** (`Administrator-Guide.md`)

```markdown
# 🧑‍💻 Administrator (Collector) Guide

This section covers the operational aspects for the group administrators.

## System Workflow Overview

1.  **Group Setup:** Register as the first Collector/Admin.
2.  **Member Onboarding:** Add new members using the [Member Management] screen.
3.  **Contribution Cycle:** Define the weekly/monthly contribution amount and the payout cycle (order).
4.  **Daily Operations:** Use the [Contribution Control] module to log daily/weekly contributions.
5.  **Payouts:** Execute scheduled payouts using the [Payout Handling] module.
6.  **Reporting:** Generate [Summary Financial Statements] monthly.

## Key Modules
* **Member Management:** How to add/remove members and modify their profiles.
* **Contribution Control:** Detailed steps for updating the ledger and managing withdrawals.
````

### **4. Architecture and Database** (`Architecture-and-Database.md`)

```markdown
# 🏛️ Architecture and Database

## Architecture Overview

The SUSU system follows a simple **Monolithic Web Application** architecture based on the LAMP/LEMP stack components:
* **Presentation Layer:** HTML/CSS/JavaScript.
* **Application Layer:** PHP business logic and routing.
* **Data Layer:** MySQL database.

## Database Schema Highlights

The core of the system revolves around three main tables:

| Table Name | Purpose | Key Fields |
| :--- | :--- | :--- |
| **users** | Stores authentication and profile data for admins and members. | `user_id`, `email`, `role` (`admin`/`member`), `is_active` |
| **contributions** | Records every single deposit and withdrawal transaction. | `contribution_id`, `user_id`, `amount`, `transaction_type` (`deposit`/`payout`), `date` |
| **groups** | Manages group settings and current cycle status. | `group_id`, `collector_id`, `contribution_amount`, `current_payout_user_id` |

**Relationships:**
* **One-to-Many:** One `user` (Collector) can manage multiple `groups`.
* **One-to-Many:** One `user` (Member) can have many `contributions`.
```

### **5. Contribution Guidelines** (`Contribution-Guidelines.md`)

```markdown
# 🤝 Contribution Guidelines

We welcome contributions from the community! This project follows the MIT license, making it easy to fork and extend.

## How to Contribute

1.  **Fork** the repository on GitHub.
2.  **Clone** your fork locally.
3.  **Create a new branch** for your feature or fix (e.g., `feature/add-new-report` or `fix/payout-bug`).
4.  **Make your changes**, adhering to the existing code style.
5.  **Commit your changes** with descriptive messages (e.g., `feat: Implemented new weekly report summary`).
6.  **Push** your branch to your fork.
7.  **Open a Pull Request (PR)** to the `main` branch of the original repository.

## Development Style
* **Code Style:** Follow general PSR-2 standards for PHP.
* **Documentation:** All new functions and complex logic blocks should be commented using PHPDoc format.
* **Testing:** We encourage writing unit tests where applicable.

---

I recommend you use the default sidebar configuration provided by your Git host (GitHub/GitLab/etc.), which automatically lists all the pages, making navigation easy.
```