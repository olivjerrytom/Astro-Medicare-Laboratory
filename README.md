# Astro-Medicare-Laboratory
Astro-Medicare-Laboratory (using PHP) - Precision in every test, trust in every result – the heart of a medical laboratory
## Local Installation Guide

### Steps to Set Up
1. Download the project files.
2. Start XAMPP and ensure both Apache and MySQL services are running.
3. Open a web browser and visit [phpMyAdmin](http://localhost/phpmyadmin).
4. Create a database named `astro_medicare`.
5. Import the provided SQL file into the newly created database.
6. Move all project files to the `htdocs` folder inside your XAMPP directory.
7. Open a web browser and navigate to [Astro Medicare Laboratory](http://localhost/Astro-Medicare-Laboratory) to access the application.

## Table of Contents
- Introduction  
- Features  
- Installation  
- Configuration  
- Usage  
- Database Structure  
- Routes  
- Contribution Guidelines  

## Introduction
Astro Medicare Laboratory is a web-based platform designed to facilitate laboratory appointment scheduling, access to test results, and communication with the laboratory. Users can book appointments, view test results, and reach out for assistance through a simple interface.

## Features
- User authentication (login and registration)
- Appointment scheduling
- Test result access
- Contact support functionality

## Installation
1. Clone or download the project files.
2. Move the files to the `htdocs` directory inside the XAMPP installation folder.
3. Create a MySQL database and import the provided SQL file.
4. Configure database settings in `db_connection.php`.

## Configuration
### Database Settings:
- Update `db_connection.php` with the correct database credentials.

### Server Settings:
- Ensure that `.htaccess` overrides are enabled in Apache settings.

## Usage
1. Start XAMPP services (Apache and MySQL).
2. Open a browser and go to [Astro Medicare Laboratory](http://localhost/Astro-Medicare-Laboratory).
3. Register a new account or log in.
4. Use the platform to book appointments, check test results, and contact support.

## Database Structure
- `users` table for storing user details.
- `contact_messages` table for handling support inquiries.
- `appointments` table for scheduling appointments.

## Routes
| Route | Function |
|-------|----------|
| `/` | Homepage |
| `/home` | Homepage |
| `/appointment` | Appointment booking |
| `/test-results` | Test result access |
| `/contact` | Contact support |
| `/login` | User login |
| `/logout` | User logout |

## Contribution Guidelines
- Contributions are welcome. Ensure code is well-documented.
- Follow standard PHP coding practices.
- Submit changes via pull requests.

