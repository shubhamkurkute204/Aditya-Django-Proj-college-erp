# College-ERP Django Project - Setup Guide

This is a complete guide to set up and run the **College-ERP** project on your local machine.

---

## **Prerequisites**

Before you start, ensure you have the following installed:

- **Python 3.8+** (recommended: Python 3.10 or higher)
  - Check: `python3 --version`
- **Git** (for cloning the repo)
  - Check: `git --version`
- **pip** (Python package manager, usually comes with Python)
  - Check: `pip --version`

### Installation Links:
- Python: https://www.python.org/downloads/
- Git: https://git-scm.com/downloads

---

## **Step 1: Clone the Repository**

Open your terminal/command prompt and run:

```bash
git clone https://github.com/shubhamkurkute204/Aditya-Django-Proj-college-erp.git
cd Aditya-Django-Proj-college-erp
cd College-ERP
```

This will create a folder with the project files and navigate into it.

---

## **Step 2: Create a Python Virtual Environment**

A virtual environment keeps your project dependencies isolated from your system Python.

```bash
python3 -m venv venv
```

On **Windows**, use:
```bash
python -m venv venv
```

---

## **Step 3: Activate the Virtual Environment**

### On Linux / macOS:
```bash
source venv/bin/activate
```

### On Windows:
```bash
venv\Scripts\activate
```

**Tip:** When activated, you'll see `(venv)` at the start of your terminal prompt.

---

## **Step 4: Upgrade pip**

```bash
pip install --upgrade pip
```

---

## **Step 5: Install Dependencies**

Install all required Python packages from `requirements.txt`:

```bash
pip install -r requirements.txt
```

This will install:
- Django 3.1.1
- Pillow (image processing)
- requests (HTTP library)
- MySQL connector
- Gunicorn (for production)
- White noise (static files serving)
- And other dependencies

**Installation may take 1-2 minutes** depending on your internet speed.

---

## **Step 6: Run Database Migrations**

Django needs to set up the database. Run:

```bash
python manage.py migrate
```

This creates a SQLite database (`db.sqlite3`) with all required tables.

---

## **Step 7: Create a Superuser (Admin Account)**

To access the Django admin panel, create an admin user:

```bash
python manage.py createsuperuser
```

You'll be prompted to enter:
- **Username**: (e.g., `admin`)
- **Email**: (e.g., `admin@example.com`)
- **Password**: (make it strong!)
- **Password (again)**: (confirm)

Example:
```
Username: admin
Email: admin@example.com
Password: ****
Password (confirm): ****
Superuser created successfully.
```

---

## **Step 8: Start the Development Server**

Run the Django development server:

```bash
python manage.py runserver
```

Or to specify a port (default is 8000):
```bash
python manage.py runserver 0.0.0.0:8000
```

You should see output like:
```
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
```

---

## **Step 9: Access the Application**

Open your browser and navigate to:

- **Login Page**: http://localhost:8000/
- **Admin Panel**: http://localhost:8000/admin

### Login Credentials:
- Use the superuser credentials you created in Step 7.

**Example:**
- Email: `admin@example.com`
- Password: `yourpassword`

---

## **Important Notes**

### reCAPTCHA Bypass in Development
- The project is configured to **skip reCAPTCHA verification** when `DEBUG=True` (development mode).
- This allows you to log in without needing Google reCAPTCHA keys.
- **For production**, you'll need to:
  1. Set `DEBUG=False` in `settings.py`
  2. Register your domain at https://www.google.com/recaptcha/admin
  3. Set environment variables:
     ```bash
     export RECAPTCHA_SITE_KEY="your_site_key"
     export RECAPTCHA_SECRET_KEY="your_secret_key"
     ```

### Database
- The project uses **SQLite** by default (file: `db.sqlite3`)
- For production, consider using **MySQL** or **PostgreSQL**
- To switch to MySQL, update `DATABASES` in `college_management_system/settings.py`

### Static Files
- Static files (CSS, JS, images) are served from `main_app/static/`
- Run this command if static files don't load:
  ```bash
  python manage.py collectstatic --noinput
  ```

---

## **Stopping the Server**

Press `CTRL + C` in your terminal to stop the development server.

---

## **Deactivate Virtual Environment**

When you're done, deactivate the virtual environment:

```bash
deactivate
```

---

## **Troubleshooting**

### Issue: `python3: command not found`
- **Solution**: Install Python from https://www.python.org/downloads/
- On macOS, you might need to use `python3` instead of `python`

### Issue: `ModuleNotFoundError: No module named 'django'`
- **Solution**: Make sure:
  1. Virtual environment is activated (you see `(venv)` in prompt)
  2. You ran `pip install -r requirements.txt`

### Issue: Port 8000 already in use
- **Solution**: Use a different port:
  ```bash
  python manage.py runserver 8001
  ```

### Issue: `django.db.utils.OperationalError`
- **Solution**: Run migrations again:
  ```bash
  python manage.py migrate
  ```

### Issue: Static files not loading (CSS/images not showing)
- **Solution**: Run:
  ```bash
  python manage.py collectstatic --noinput
  ```

---

## **Project Structure**

```
College-ERP/
├── manage.py                           # Django management script
├── requirements.txt                    # Python dependencies
├── db.sqlite3                          # Database file
├── college_management_system/          # Project settings
│   ├── settings.py                    # Django configuration
│   ├── urls.py                        # URL routing
│   ├── wsgi.py                        # WSGI for deployment
│   └── asgi.py                        # ASGI for deployment
├── main_app/                          # Main Django app
│   ├── models.py                      # Database models
│   ├── views.py                       # View functions
│   ├── urls.py                        # App URL routing
│   ├── admin.py                       # Admin configuration
│   ├── templates/                     # HTML templates
│   │   ├── main_app/
│   │   ├── hod_template/             # Head of Department templates
│   │   ├── staff_template/           # Staff templates
│   │   └── student_template/         # Student templates
│   └── static/                        # CSS, JS, images
├── media/                             # User-uploaded files
└── README.md                          # Project documentation
```

---

## **Features of College-ERP**

- **Multi-role System**: Admin (HOD), Staff, and Students
- **Attendance Management**: Track student and staff attendance
- **Result Management**: Add and view exam results
- **Leave Management**: Apply for and manage leaves
- **Notifications**: Send notifications to users
- **Feedback System**: Collect feedback from staff and students
- **Admin Dashboard**: Manage courses, sessions, and users

---

## **Common Commands**

| Command | Description |
|---------|-------------|
| `python manage.py runserver` | Start development server |
| `python manage.py migrate` | Apply database migrations |
| `python manage.py makemigrations` | Create new migrations |
| `python manage.py createsuperuser` | Create admin user |
| `python manage.py shell` | Open Django shell |
| `python manage.py collectstatic` | Collect static files |
| `python manage.py test` | Run tests |

---

## **For Production Deployment**

When deploying to production:

1. Set `DEBUG = False` in `settings.py`
2. Set proper `ALLOWED_HOSTS`
3. Use environment variables for secrets (SECRET_KEY, reCAPTCHA keys, etc.)
4. Use PostgreSQL or MySQL instead of SQLite
5. Use Gunicorn as application server
6. Use Nginx or Apache as reverse proxy
7. Enable HTTPS with SSL certificates

---

## **Support & Questions**

For issues or questions:
1. Check the troubleshooting section above
2. Review Django documentation: https://docs.djangoproject.com/
3. Check project README.md for additional info

---

## **Quick Start Summary**

```bash
# Clone repo
git clone https://github.com/shubhamkurkute204/Aditya-Django-Proj-college-erp.git
cd Aditya-Django-Proj-college-erp/College-ERP

# Setup environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# Setup database
python manage.py migrate
python manage.py createsuperuser

# Run server
python manage.py runserver

# Open browser to http://localhost:8000/
```

---

**Happy coding! 🚀**
