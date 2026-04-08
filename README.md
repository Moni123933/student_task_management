Student Task Manager System
Project Overview
A professional task management web application built for students to organize their daily academic and personal activities. The system features a modern, high-level user interface and a secure backend.

Tech Stack
Backend: Python, Flask

Database: SQLite / MySQL

Frontend: HTML, CSS (Tailwind), Plus Jakarta Sans Font

Key Features
User Authentication: Students can register and log in to their own private accounts.

Personalized Dashboard: A clean, high-level interface to view and manage tasks.

Full CRUD Functionality: * Create: Add new tasks easily.

Read: View a dynamic list of all current tasks.

Update: (Expandable) Track task status.

Delete: Remove tasks once they are completed.

Responsive Design: Works perfectly on both laptops and mobile devices.

Folder Structure
Plaintext
student_os/
├── app.py              # Backend logic and Database configuration
├── database.db         # Relational database file
└── templates/          # Frontend pages
    ├── layout.html     # Main dashboard frame and navigation
    ├── login.html      # Professional sign-in and register page
    └── dashboard.html  # Task management area
How to Run
Install Flask:
pip install flask flask-sqlalchemy

Run the application:
python app.py

Access in Browser:
Open http://127.0.0.1:5000

Project Status
Completed: Core CRUD and Authentication modules.
