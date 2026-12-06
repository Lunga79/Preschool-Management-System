# Little Stars Preschool Digital Services System

A web-based application developed to support preschool administration, public engagement, online admissions, recruitment, and digital content management.

## 1. Project Overview

The **Little Stars Preschool Digital Services System** is a web-based application developed using PHP, MySQL, HTML5, CSS3, and JavaScript. It provides an integrated digital platform through which parents, prospective employees, website visitors, and administrators can access and manage relevant preschool services.

The system enables parents and guardians to submit admission applications online, prospective employees to apply for advertised vacancies, and visitors to access institutional information, school events, and gallery content.

It also provides an authenticated administrative interface for managing and publishing website information.

## 2. Project Objectives

The primary objectives of the system are to:

- Develop a dynamic, database-driven preschool website.
- Improve access to institutional information and school announcements.
- Facilitate online student admission applications.
- Support the publication and management of employment opportunities.
- Enable online submission of employment applications and supporting documents.
- Provide dynamic school calendar and gallery management.
- Implement email communication through SMTP integration.
- Provide secure, session-based access to administrative functionality.
- Reduce reliance on manual processes for receiving and managing online applications.

## 3. System Features

### 3.1 Public Interface

The public interface provides access to the following website modules:

| Module | Functionality |
|---|---|
| Home Page | Provides the main entry point to the website and navigation to available services. |
| About Page | Presents the school's institutional information, background, mission, and vision. |
| Gallery | Displays categorised school images and supports image preview functionality. |
| School Calendar | Displays school events retrieved dynamically from the database. |
| Careers | Publishes available employment opportunities and provides application links. |
| Student Admissions | Provides an online form for parents or guardians to submit admission applications. |
| Employment Applications | Allows prospective employees to apply for advertised positions and upload supporting documents. |

### 3.2 Student Admission Management

The admission module facilitates the electronic submission of student admission applications.

Its functionality includes:

- Capturing parent or guardian information.
- Capturing prospective learner information.
- Uploading proof-of-payment documents.
- Storing admission application records in MySQL.
- Sending email notifications to the administrator.
- Sending acknowledgement emails to applicants where email delivery is successful.

### 3.3 Recruitment and Employment Applications

The recruitment module enables prospective employees to view advertised vacancies and submit employment applications online.

Its functionality includes:

- Displaying available employment opportunities.
- Capturing applicant personal information.
- Associating applications with the relevant advertised position.
- Uploading curriculum vitae (CVs).
- Uploading identification documents.
- Uploading academic or professional certificates.
- Storing employment application records in the database.
- Sending application notifications to the administrator with supporting documents attached.
- Sending acknowledgement emails to applicants where email delivery is successful.

### 3.4 Administrative Management

The administrative interface provides authorised administrators with a centralised environment for managing website content.

The administrative functionality includes:

- Administrator login and session-based authentication.
- Administrative dashboard.
- Creating, editing, updating, and deleting job postings.
- Creating, editing, updating, and deleting school calendar events.
- Uploading and removing gallery images.
- Managing information published on the website.
- Logging out and terminating administrative sessions.

Access to protected administrative pages is restricted to authenticated administrators.

## 4. Technology Stack

The system was developed using the following technologies:

| Technology | Application |
|---|---|
| PHP | Server-side programming and application logic. |
| MySQL | Relational database management and data storage. |
| HTML5 | Structuring website content and web pages. |
| CSS3 | Styling and presentation of the user interface. |
| JavaScript | Client-side interactions and interface functionality. |
| PHPMailer | Email composition and SMTP communication. |
| Gmail SMTP | Outgoing email delivery. |
| Apache | Web server for hosting and executing the application. |
| XAMPP | Local development and testing environment. |

## 5. System Architecture

The application follows a client-server architecture consisting of the following components:

**Presentation Layer**

HTML5, CSS3, and JavaScript provide the user interface through which visitors and administrators interact with the system.

**Application Layer**

PHP processes incoming requests, validates submitted information, executes application logic, and coordinates communication between the presentation layer and the database.

**Database Layer**

MySQL stores and retrieves information relating to administrators, admission applications, employment applications, job postings, calendar events, and gallery records.

**Email Integration Layer**

PHPMailer integrates with Gmail SMTP to facilitate outgoing email notifications and applicant acknowledgement messages.

### Application Processing Flow

1. A visitor or administrator accesses the application through a web browser.
2. The browser sends a request to the Apache web server.
3. PHP processes the request and executes the relevant application logic.
4. Where necessary, the application communicates with MySQL to retrieve or store information.
5. The server returns the appropriate response to the browser.
6. Where applicable, PHPMailer handles outgoing email communication.

## 6. Database Design

The application uses a MySQL relational database named:

`preschool`

The principal database tables are:

| Table | Description |
|---|---|
| `admin` | Stores administrator account information. |
| `calendar` | Stores school events and their associated information. |
| `gallery` | Stores gallery image records and related details. |
| `jobs` | Stores employment opportunities published on the website. |
| `applications` | Stores student admission application information. |
| `job_applications` | Stores employment application information and supporting document references. |

Database connectivity is configured in:

`config/config.php`

The database must be created and populated using the corresponding SQL database export before the application can function correctly.

## 7. Project Directory Structure

The principal application directories and files are organised as follows:

```text
Little-Stars/
│
├── admin/
│   ├── admin-login.php
│   ├── admin-dashboard.php
│   ├── admin-gallery.php
│   ├── admin-jobs.php
│   ├── admin-calender.php
│   └── admin-logout.php
│
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
│
├── config/
│   └── config.php
│
├── vendor/
│   └── phpmailer/
│
├── uploads/
│
├── job_uploads/
│
├── index.php
├── about.php
├── gallery.php
├── calendar.php
├── careers.php
├── apply.php
└── apply-jobs.php
```

*Note: This represents the principal project structure. Additional files and directories may be included in the complete application.*

## 8. Installation and Configuration

### 8.1 Prerequisites

The following software and services are required:

- PHP-compatible development environment.
- XAMPP or an equivalent local server environment.
- Apache web server.
- MySQL database server.
- PHP-supported web browser.
- PHPMailer library.

### 8.2 Clone the Repository

Clone the project repository using Git:

```bash
git clone YOUR_REPOSITORY_URL
```

Alternatively, download the repository as a ZIP file and extract its contents.

### 8.3 Deploy the Application

For a XAMPP installation, copy the project folder into:

```text
C:\xampp\htdocs\
```

### 8.4 Start the Server

Open the XAMPP Control Panel and start:

- Apache
- MySQL

Ensure both services are running.

### 8.5 Configure the Database

1. Open phpMyAdmin at `http://localhost/phpmyadmin/`.
2. Create a database named `preschool`.
3. Import the project's SQL database export.
4. Open `config/config.php`.
5. Verify the database connection settings against your local MySQL configuration.

### 8.6 Configure Email Services

The application uses PHPMailer with Gmail SMTP for outgoing email communication.

Configure the following environment variable:

```text
GMAIL_APP_PASSWORD
```

Use a Gmail App Password generated for an account with two-step verification enabled.

Do not store email passwords or SMTP credentials directly in publicly accessible source files.

### 8.7 Configure File Upload Directories

Ensure that the following directories exist and have appropriate write permissions:

```text
uploads/
job_uploads/
```

Their purposes are:

- `uploads/`: Gallery images and admission proof-of-payment documents.
- `job_uploads/`: Employment application documents, including CVs, identification documents, and certificates.

### 8.8 Access the Application

After completing the configuration, open:

```text
http://localhost/Little-Stars/
```

The public website should be accessible through the browser.

## 9. Security Considerations

The system implements session-based authentication to restrict access to administrative functionality.

Security considerations include:

- Restricting protected administrative pages to authenticated sessions.
- Validating submitted application information.
- Validating uploaded files and permitted file formats.
- Managing database interactions through PHP.
- Keeping SMTP credentials outside publicly accessible source code.
- Terminating administrator sessions during logout.

Further security improvements recommended before production deployment include:

- Implementing password hashing using `password_hash()` and `password_verify()`.
- Using prepared statements consistently for database operations.
- Implementing Cross-Site Request Forgery (CSRF) protection.
- Strengthening file upload validation and access restrictions.
- Configuring HTTPS.
- Introducing login attempt restrictions.
- Implementing appropriate access controls and activity logging.

## 10. Future Enhancements

Potential future developments include:

- Parent and guardian accounts.
- Student information management.
- Staff account management.
- Role-based access control.
- Student attendance management.
- School fee management.
- Online payment integration.
- Application status tracking.
- Administrative reporting and analytics.
- Deployment to a production hosting environment.

These are proposed enhancements and are not represented as existing functionality.

## 11. Intended Use

The Little Stars Preschool Digital Services System was developed for educational and practical web development purposes.

The project demonstrates the application of server-side programming, relational database management, web interface development, file upload processing, session-based authentication, and SMTP email integration in the development of an institutional digital services platform.

## 12. Author and Project Information

**Project Name:** Little Stars Preschool Digital Services System

**Project Type:** Web-Based Application

**Primary Technologies:** PHP, MySQL, HTML5, CSS3, and JavaScript

**Development Environment:** XAMPP

**Database:** MySQL

**Email Integration:** PHPMailer and Gmail SMTP

---

*Little Stars Preschool Digital Services System - Connecting school information, admissions, recruitment, and administrative services through a unified digital platform.*
