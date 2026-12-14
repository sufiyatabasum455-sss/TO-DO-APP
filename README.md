# 📝 Todo List Management System

A modern and responsive Todo List Management System built using **HTML, CSS, Bootstrap 5, Python, and Flask**. This application helps users manage their daily tasks efficiently through a clean and attractive dashboard.

## 🚀 Project Overview

The Todo App is designed to make task management simple and organized. Users can create, view, edit, delete, and complete tasks. The application also provides separate views for pending and completed tasks.

The project features a modern SaaS dashboard design with a purple and lavender color theme, clean layouts, rounded cards, and a responsive interface.

## 🛠️ Technologies Used

### Frontend
- HTML5
- CSS3
- Bootstrap 5

### Backend
- Python
- Flask

### Database
- SQLite

## ✨ Features

- **Add Tasks:** Create new tasks with a title and description.
- **View Tasks:** Display all tasks in an organized dashboard.
- **Edit Tasks:** Update existing task details.
- **Delete Tasks:** Remove tasks that are no longer required.
- **Complete Tasks:** Mark tasks as completed.
- **Pending Tasks:** View tasks that are yet to be completed.
- **Completed Tasks:** View all finished tasks.
- **Dashboard Statistics:** Display total, pending, and completed task counts.
- **Responsive Design:** Access the application on desktop, tablet, and mobile devices.

## 🎨 UI Design

The application follows a modern SaaS dashboard design.

- Purple and lavender color palette.
- Clean and minimal interface.
- Dark purple sidebar navigation.
- White cards with soft shadows.
- Rounded buttons and components.
- Responsive Bootstrap layouts.

## 📂 Project Structure

```text
todo_app/
│
├── app.py
├── database.db
├── requirements.txt
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── add_task.html
│   ├── edit_task.html
│   └── delete_task.html
│
└── static/
    └── css/
        └── style.css
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project Folder

```bash
cd todo_app
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
python app.py
```

### 5. Open in Browser

```text
http://127.0.0.1:5000/
```

## 🗄️ Database

The application uses SQLite to store task information.

The tasks table contains:

| Column | Description |
|---|---|
| id | Unique task ID |
| title | Task title |
| description | Task description |
| status | Pending or Completed |
| created_at | Task creation date |

## 🎯 Learning Outcomes

Through this project, users can gain practical experience in:

- Python programming.
- Flask application development.
- HTML and CSS.
- Bootstrap 5 components and layouts.
- Database connectivity using SQLite.
- CRUD operations (Create, Read, Update, Delete).
- Flask routing and template rendering.
- Frontend and backend integration.

## 🔮 Future Enhancements

- User registration and login.
- Task priority management.
- Task due dates and reminders.
- Search and sorting functionality.
- User-specific task management.

## 👨‍💻 Project Information

**Project Name:** Todo List Management System

**Category:** Web Development

**Purpose:** To develop a simple and user-friendly task management application using Python Flask and frontend technologies.

---

⭐ If you find this project useful, feel free to star the repository!
