# 🧪 Astro Medicare Laboratory With PHP

### Precision in Every Test, Trust in Every Result.

Astro Medicare Laboratory is a web-based laboratory management platform developed using **PHP and MySQL**. The application provides a digital interface for laboratory appointment scheduling, test result access, user authentication, and communication with laboratory support.

The project focuses on simplifying laboratory-related interactions through a database-driven web application with a responsive user interface and server-side processing.

---

## 🚀 Features

- **User Authentication:** Session-based user authentication and access control.
- **Appointment Booking:** Allows authenticated users to schedule laboratory tests by selecting test types and appointment dates.
- **Test Results:** Provides an interface for accessing laboratory test results.
- **Contact Support:** Enables users to communicate with the laboratory through a contact form.
- **Database Integration:** Stores user information, appointments, and contact messages using MySQL.
- **Responsive Interface:** Uses Bootstrap to create a responsive and accessible web interface.
- **Secure Database Queries:** Implements prepared statements using PHP MySQLi for database operations.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Backend | PHP |
| Database | MySQL |
| Frontend | HTML5, CSS3, JavaScript |
| UI Framework | Bootstrap 5.3 |
| Database Connectivity | PHP MySQLi |
| Authentication | PHP Sessions |
| Local Development | XAMPP |
| Database Management | phpMyAdmin |
| Version Control | Git, GitHub |

## 📸 Application Modules

### 1. User Authentication
Session-based authentication to manage user access to protected application pages.

### 2. Appointment Management
Users can book laboratory appointments by providing their details, selecting a test type, and choosing an appointment date.

### 3. Test Results
A dedicated section for users to access their laboratory test results.

### 4. Contact Support
A contact interface for submitting inquiries and communicating with laboratory support.

## 📂 Project Structure

```text
Astro-Medicare-Laboratory/
│
├── DATABASE/
│   └── Database SQL files
│
├── assets/
│   └── Application assets
│
├── config/
│   └── db_connection.php
│
├── appointment.php
├── book_appointment.php
├── contact.php
├── home.php
├── login.php
├── submit_contact.php
├── test-results.php
├── styles.css
│
├── LICENSE
└── README.md
```

## ⚙️ Installation & Setup

Follow these steps to run the application locally.

### Prerequisites

- XAMPP
- PHP
- MySQL
- Web browser

### Step 1: Clone the Repository

```bash
git clone https://github.com/olivjerrytom/Astro-Medicare-Laboratory.git
```

### Step 2: Move Project to XAMPP

Move the cloned project folder into the XAMPP `htdocs` directory.

Example:

```text
C:/xampp/htdocs/Astro-Medicare-Laboratory/
```

### Step 3: Start Apache and MySQL

Open the XAMPP Control Panel and start:

- Apache
- MySQL

### Step 4: Create the Database

1. Open phpMyAdmin.
2. Create a database named `astro_medicare`.
3. Import the SQL file provided inside the `DATABASE` directory.

### Step 5: Configure Database Connection

Open:

```text
config/db_connection.php
```

Update the database connection details according to your local MySQL configuration.

### Step 6: Run the Application

Open your browser and navigate to:

```text
http://localhost/Astro-Medicare-Laboratory/login.php
```

## 🗄️ Database Overview

The application uses MySQL for persistent data management.

The documented database tables include:

| Table | Purpose |
|---|---|
| users | Stores user information |
| appointments | Stores laboratory appointment details |
| contact_messages | Stores contact and support inquiries |

## 🎯 Project Objectives

- Develop a practical web-based laboratory management application.
- Implement backend functionality using PHP.
- Integrate MySQL for structured data storage.
- Understand session-based authentication.
- Implement database operations using PHP MySQLi.
- Build responsive web interfaces using Bootstrap.
- Handle user-submitted forms and server-side processing.

## 🔮 Future Enhancements

- Dedicated laboratory administrator dashboard.
- Advanced appointment management and scheduling.
- Improved test result management and report generation.
- Email and appointment notifications.
- Enhanced role-based access control.
- Additional security and data validation mechanisms.

## 👨‍💻 Developer

**Oliv Jerry Tom**

Master's Student in Computer Science and Applications  
Christ University, Bangalore

- GitHub: [@olivjerrytom](https://github.com/olivjerrytom)
- Portfolio: [Visit My Portfolio](http://d3iqikd4nl0oqb.cloudfront.net/)

---

⭐ If you find this project interesting, consider giving the repository a star!

