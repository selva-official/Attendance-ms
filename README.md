<div align="center">

# Attendance Management System

A role-based web application for managing student records and daily attendance, built with Laravel.

![Laravel](https://img.shields.io/badge/Laravel-10-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.1+-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-4-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)

</div>

## Overview

The application provides separate portals for **admins**, **staff** and **students**. Admins manage users and student records and view an analytics dashboard, staff mark attendance by department, and students see their own profile and attendance.

## Features

- **Role-based login** for admin, staff and student users, redirecting each role to its own dashboard
- **Student registration** with academic details (department, year, semester, section) and profile information
- **Attendance marking** by department, with student lists loaded dynamically
- **Admin analytics dashboard** with KPI cards and Chart.js charts (students by department, section and gender), filterable by department, year and section
- **Excel export** of dashboard data using SheetJS
- **Student dashboard** with profile details and photo upload (JPEG/PNG, up to 2 MB)
- **User management** for creating admin and staff accounts

## Tech stack

| Layer | Technologies |
| --- | --- |
| Backend | PHP 8.1+, Laravel 10 |
| Database | MySQL |
| Frontend | Blade templates, Bootstrap 5, jQuery, Chart.js, Bootstrap Icons, Font Awesome |
| Tooling | Composer, Vite |

## Project structure

```text
app/
  Http/Controllers/SelvaController.php   # authentication, students, attendance, dashboards
  Models/Student.php, User.php
resources/views/
  welcomelogin.blade.php                 # role selection
  welcome.blade.php                      # login form
  homepage.blade.php                     # admin dashboard
  register.blade.php                     # student / user registration
  mark_attendance.blade.php              # attendance marking
  staff_dashboard.blade.php
  student_dashboard.blade.php
routes/web.php
```

## Getting started

**Requirements:** PHP 8.1+, Composer, MySQL.

```bash
git clone https://github.com/selva-official/Attendance-ms.git
cd Attendance-ms
composer install
cp .env.example .env
php artisan key:generate
```

Set the `DB_*` values in `.env` for your MySQL database, then run:

```bash
php artisan migrate
php artisan serve
```

Open http://127.0.0.1:8000 in your browser.

> **Note:** The migrations in this repository create the `users` table (including the `role` column). The `students` and `attendance` tables used by the application are not yet included as migrations and need to be created in the database separately.

## Author

**Selva N**, Full Stack Developer
[GitHub](https://github.com/selva-official) · [LinkedIn](https://linkedin.com/in/selva-n) · [Portfolio](https://selva2807.netlify.app)
