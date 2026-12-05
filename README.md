# CardiacCare Backend

Django REST backend for a cardiac disease (CAD) prediction system. Uses a scikit-learn ML model to predict coronary artery disease risk from patient data, with MySQL for storage and CORS configured for a React frontend.

## Tech Stack

- Django + Django REST Framework
- MySQL
- scikit-learn (ML prediction)
- React frontend (separate repo)

## Setup

Requires Python 3.11.4+ and MySQL.

```bash
# 1. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\Activate.ps1

# 2. Install dependencies
pip install -r requirements.txt

# 3. Configure the database in cad_predictor/settings.py
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'CardiacCare',
        'USER': '<your_userID>',
        'PASSWORD': '<your_pass>',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}

# 4. Migrate and run
python manage.py makemigrations
python manage.py migrate
python manage.py runserver 8000
```

Server runs at `http://localhost:8000`.
