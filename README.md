# Tawarud — Freelance Marketplace Platform

## Overview

This project is a freelance marketplace platform that allows clients to post their projects and connect with freelancers to outsource work or submit offers. The project includes user interfaces for both freelancers and clients, an admin dashboard for site management, a chat system, a rating and request system, project management with sample portfolios, and email support via the PHPMailer library.

The project is written in PHP and uses a MySQL / MariaDB database (a SQL dump file is included in the project). It was developed to run locally using an environment like XAMPP or any stack that provides Apache, MySQL, and PHP.

## Key Features

- User registration and login for both clients and freelancers.
- Post projects and job requests.
- Submit proposals on projects and track proposal status.
- Rating and review system for freelancers.
- Portfolio gallery for each freelancer.
- Built-in chat between clients and freelancers.
- Admin dashboard for site management.
- Email sending (PHPMailer) and OAuth configuration in the `User/mail` folder.

## Technologies Used

- PHP (version used during development: PHP 8.x)
- MySQL / MariaDB
- HTML / CSS / JavaScript
- PHPMailer (included in `User/mail`)

## System Requirements

- XAMPP or any Apache + MySQL + PHP environment.
- PHP 8.0 or higher (PHP 8.1+ recommended).
- MySQL / MariaDB database.

## Local Project Setup (Windows / XAMPP)

1. Copy the project folder to XAMPP's `htdocs` folder. For example:

	`C:\xampp\htdocs\Tawarod-main`

2. Start Apache and MySQL from the XAMPP control panel.

3. Open phpMyAdmin (http://localhost/phpmyadmin), create a new database named `case02`, or import the `Tawarod-main/case02.sql` dump file directly:

	- In phpMyAdmin: select Import, then choose the file `Tawarod-main/case02.sql`.

4. Verify the database connection settings in the following files:

	- `Tawarod-main\Admin\connection.php`
	- `Tawarod-main\User\connection.php`

	Current default values in the project:

	- host: `localhost`
	- username: `root`
	- password: `` (empty)
	- database: `case02`

	Modify these values if your MySQL settings are different.

5. Open the site in your browser:

	- User panel (example): http://localhost/Tawarod-main/User/index.php
	- Admin panel (example): http://localhost/Tawarod-main/Admin/login_admin.php

Note: The folder name in the path affects the access URL; make sure the folder name in `htdocs` is correct.

## Email Configuration

The project includes the PHPMailer library in `User/mail`. There are ready-made OAuth/Token files (such as `get_oauth_token.php`) — review the folder to update email settings (such as API credentials or Gmail account details) if you want to enable email sending.

## Folder Structure (Summary)

- `Tawarod-main/` — Main project folder.
  - `Admin/` — Admin dashboard files (login and management).
  - `User/` — User interface, registration, projects, chat, email files (PHPMailer), and assets (css, js, images).
  - `business/` — Contains resources and business logic services.
  - `ERD/` — Database schema and design files (e.g., PDF).
  - `case02.sql` — Database dump (includes tables and test data).

## Security Notes and Tips

- Database connection credentials are stored in PHP files (unencrypted). When deploying to a production environment, store connection settings securely (configuration file outside the repository or environment variables) and do not leave the password empty.
- Ensure proper folder permissions and secure file uploads.
- Replace or remove test account passwords if they are sensitive before uploading the project.

## Test Cases and Sample Data

The `case02.sql` file contains tables and test data (including admin accounts, sample users, and projects) to facilitate local testing.

## Project Notes (Assumptions)

- I assumed that the default development environment is XAMPP on Windows and that the default database name is `case02` (according to the `connection.php` files).
- If you want to deploy the project on external hosting or use different credentials, update the connection files or use environment variables.



