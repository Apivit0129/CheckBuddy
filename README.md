# CheckBuddy

CheckBuddy is a modern, intuitive task management application built with Django. It helps users organize their projects and tasks efficiently with a clean and responsive user interface.

## Features

-   **Project Management**: Create, edit, and delete projects to organize your work.
-   **Task Tracking**: Add tasks to projects, set priorities, due dates, and track their status (To Do, In Progress, Done).
-   **Dashboard**: Get a high-level overview of your productivity with task statistics, recent activities, and quick actions.
-   **User Authentication**: Secure signup and login functionality to keep your data private.
-   **Responsive Design**: A beautiful, mobile-friendly interface built with Bootstrap and custom CSS.
-   **Performance Optimized**: Efficient database queries ensure a fast and smooth experience.

## Tech Stack

-   **Backend**: Django 5.2.8 (Python)
-   **Frontend**: HTML5, CSS3, Bootstrap 5
-   **Database**: SQLite (Development)
-   **Icons**: Font Awesome

## Installation

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd checkbuddy
    ```

2.  **Create and activate a virtual environment:**
    ```bash
    python -m venv venv
    # Windows
    venv\Scripts\activate
    # macOS/Linux
    source venv/bin/activate
    ```

3.  **Install dependencies:**
    ```bash
    pip install django
    ```

4.  **Apply migrations:**
    ```bash
    python manage.py migrate
    ```

5.  **Create a superuser (optional):**
    ```bash
    python manage.py createsuperuser
    ```

6.  **Run the development server:**
    ```bash
    python manage.py runserver
    ```

7.  **Access the application:**
    Open your browser and go to `http://127.0.0.1:8000/`.

## Usage

1.  **Sign Up/Login**: Create an account or log in to access your dashboard.
2.  **Create a Project**: Click "New Project" on the dashboard to start organizing.
3.  **Add Tasks**: Create tasks within projects or directly from the dashboard.
4.  **Manage Progress**: Update task status and view your progress on the dashboard stats cards.

## License

This project is open source and available under the [MIT License](LICENSE).
