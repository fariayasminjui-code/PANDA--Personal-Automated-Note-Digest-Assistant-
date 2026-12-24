# PANDA – Personal Automated Note Digest Assistant 

PANDA is a web-based Personal Note Management and Automatic Text Summarization System. It helps users create, manage, store, and generate summaries of their personal notes.

The system uses Laravel as the backend framework, MySQL as the database, and Python for extractive text summarization.

🎯 **Project Objectives**

Provide a secure user registration and login system.
Allow users to create, view, edit, and delete personal notes.
Automatically generate summaries from note content.
Maintain summary history.
Record login activities.
Provide an administrative dashboard for monitoring system information.

✨ **Main Features**

User Features
User Registration and Login
Secure Authentication
Create, Read, Update, and Delete Notes (CRUD)
Automatic Text Summarization
Summary History
Personal Note Management
Admin Features
Admin Login and Authentication
Admin Dashboard
View Total Registered Users
View Total Notes
View Total Generated Summaries
Monitor Login Activities
View User Information
Role-Based Access Control

🛠️ **Technologies Used**

*Technology	Purpose*

HTML	Frontend Structure
CSS	User Interface Design
JavaScript	Frontend Interaction
PHP	Backend Programming
Laravel	Backend Framework
Python 3	Text Summarization
MySQL	Database Management
XAMPP	Local Development Server
phpMyAdmin	Database Management
Composer	PHP Dependency Management
Visual Studio Code	Code Editor

🗄️ **Database Structure**

*Database Name: panda_db*

**PANDA contains four main application tables:**

Table Name	Description
users	Stores user and admin information
notes	Stores personal notes
summaries	Stores generated summaries
login_logs	Stores login activity records
Database Relationships
USERS → NOTES (One-to-Many)
NOTES → SUMMARIES (One-to-Many)
USERS → LOGIN_LOGS (One-to-Many)

⚙️ **Installation and Setup**
Requirements
Windows / Linux
XAMPP
PHP 8.2 or compatible version
Composer
Python 3
MySQL

**Step 1: Clone the Repository**

git clone https://github.com/YOUR-USERNAME/PANDA.git

**Step 2: Open the Project Folder**

cd PANDA

**Step 3: Install PHP Dependencies**

composer install

**Step 4: Configure Environment**

Copy .env.example to .env.

**Configure the database connection:**

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=panda_db
DB_USERNAME=root
DB_PASSWORD=

Update the values according to your local MySQL configuration.

**Step 5: Generate Application Key**

php artisan key:generate

**Step 6: Create Database**

Start Apache and MySQL from XAMPP.
Open phpMyAdmin.
Create a database named panda_db.

**Step 7: Run Database Migrations**

php artisan migrate

**Step 8: Configure Python**

Install Python 3 and ensure the Python executable is available.

**Check the Python installation:**

python --version
Verify the Python summarization script and its configuration according to the project source code.

**Step 9: Run the Application**
php artisan serve

**Open the application in your browser:**

http://127.0.0.1:8000

🔐 **Security Features**

Password Hashing
Authentication and Authorization
Role-Based Access Control
CSRF Protection
Input Validation
Login Throttling
Admin Middleware
User-Specific Note Access

🧠 **Summarization Method**

PANDA uses a Python-based extractive text summarization approach to generate summaries from user-provided notes.

The summarization process does not require an external AI API or paid LLM service.

🚀 **Future Improvements**

PDF Note Upload
Multilingual Summarization
Advanced Search
Summary Export
Improved User Interface
Cloud Deployment

📌 **Note**

This project is developed for academic purposes as part of the CSE 202 course.

📄 **License**

This project is intended for academic and educational purposes.
