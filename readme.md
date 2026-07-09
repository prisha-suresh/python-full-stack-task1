# User Management Web Application

## Project Description

This is a Python Full Stack Web Application developed using Flask, HTML, CSS, and SQLite. The application allows users to add their details through a web form, stores the information in a SQLite database, and displays all users in a table.

---

## Features

- Add new user details
- Store user information in SQLite database
- Display all users in a table
- Delete users (Optional)
- Simple and user-friendly interface

---

## Technologies Used

- Python
- Flask
- HTML
- CSS
- SQLite
- Visual Studio Code

---

## Project Folder Structure

```
User-Management-Web-Application
│
├── app.py
├── database.db
├── templates
│   └── index.html
├── static
│   └── style.css
└── README.md
```

---

## Project Flow

1. User opens the application.
2. User enters Name, Email, and Phone Number.
3. User clicks the **Add User** button.
4. Flask receives the form data.
5. The data is stored in the SQLite database.
6. Flask retrieves all user records.
7. The user list is displayed in a table.
8. Users can optionally delete records from the table.

---

## Database

Database Name:
```
database.db
```

Table Name:
```
users
```

Columns:
- id
- name
- email
- phone

---

## How to Run the Project

1. Open the project folder in Visual Studio Code.
2. Open the terminal.
3. Run the following command:

```bash
python app.py
```

4. Open your browser and visit:

```
http://127.0.0.1:5000
```

---

## Output

The application provides:

- User Input Form
- User Details Table
- SQLite Database Storage
- Delete User Option (Optional)

---

## Learning Outcome

This project demonstrates the integration of:

- Frontend (HTML & CSS)
- Backend (Python Flask)
- Database (SQLite)

It provides a basic understanding of Full Stack Web Development using Python.

---

## Developed By

**Name:** Prisha Kumar

**Course:** Python Full Stack Web Development Internship
