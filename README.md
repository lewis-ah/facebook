# Facebook Authentication App

A Flask-based web application with Facebook-themed UI featuring login, logout, and signup functionality.

## Features

- ✅ User Login
- ✅ User Logout
- ✅ User Sign Up
- ✅ Facebook-themed UI design
- ✅ Session management with Flask-Login
- ✅ Password hashing for security
- ✅ Form validation

## Installation

1. Install dependencies:
```bash
pip install -r requirements.txt
# or if using uv
uv pip install -e .
```

2. Set up environment variables (optional):
Create a `.env` file in the root directory:
```
SECRET_KEY=your-secret-key-here
DB_URI=sqlite:///facebook_auth.db
FLASK_DEBUG=True
```

3. Run the application:
```bash
python main.py
```

4. Open your browser and navigate to:
```
http://127.0.0.1:5000
```

## Project Structure

```
facebook-auth/
├── app/
│   ├── __init__.py          # Flask app factory
│   ├── configs.py           # Configuration classes
│   ├── extensions.py        # Flask extensions (db, migrate, login_manager)
│   ├── forms/               # WTForms
│   │   ├── loginForm.py
│   │   └── signUpForm.py
│   ├── models/              # Database models
│   │   └── users.py
│   ├── routes/              # Blueprints
│   │   ├── auth_bp.py       # Authentication routes
│   │   └── main_bp.py       # Main routes
│   └── templates/           # Jinja2 templates
│       ├── base.html
│       ├── auth/
│       │   ├── login.html
│       │   └── signup.html
│       └── home.html
├── main.py                  # Application entry point
├── pyproject.toml           # Project dependencies
└── README.md
```

## Usage

1. **Sign Up**: Create a new account at `/signup`
2. **Login**: Log in with your credentials at `/login`
3. **Home**: After logging in, you'll be redirected to `/home`
4. **Logout**: Click the "Log Out" button to end your session

## Database

The application uses SQLite by default. The database file will be created automatically when you first run the application.

To use migrations:
```bash
flask db init
flask db migrate -m "Initial migration"
flask db upgrade
```


