# Django + PostgreSQL ORM Template

Minimal Django project template for practicing:

- Django models
- migrations
- PostgreSQL connectivity
- environment-based settings with `.env`

---

## Files to keep in the repo

- manage.py  
- settings.py  
- requirements.txt  
- README.md  
- .env.example  
- app folder(s), including migrations/

---

## Files not to commit

- virtual environment folders (venv/, djangoenv/)  
- .env  
- __pycache__/  
- local database files if used  

---

## Lab Environment Setup (IBM Skills Network)

cd ormtemplate  
pip install virtualenv  
virtualenv djangoenv  
source djangoenv/bin/activate  
pip install -r requirements.txt  

Create a `.env` file in the project root:

DB_NAME=postgres  
DB_USER=postgres  
DB_PASSWORD= (from postgres setup)  
DB_HOST=postgres  
DB_PORT=5432  

Run migrations:

python3 manage.py makemigrations orm  
python3 manage.py migrate  

Run the test script:

python3 test.py  

---

## Local Setup

git clone <your-repo-url>  
cd <your-project-folder>  

Create and activate a virtual environment (Linux/macOS):

python3 -m venv venv  
source venv/bin/activate  

Create and activate a virtual environment (Windows PowerShell):

python -m venv venv  
venv\Scripts\Activate.ps1  

Install dependencies:

pip install -r requirements.txt  

Create a `.env` file in the project root:

DB_NAME=mydatabase  
DB_USER=myuser  
DB_PASSWORD=mypassword  
DB_HOST=localhost  
DB_PORT=5432  

Run migrations:

python manage.py makemigrations orm  
python manage.py migrate  

Run the test script:

python test.py  

---

## Updating dependencies

pip freeze > requirements.txt  

---

## Notes

- settings.py stays in the repo  
- secrets go in .env (not committed)  
- requirements.txt defines dependencies  
- migrations should be committed in real projects  

---

## Example .env.example

DB_NAME=  
DB_USER=  
DB_PASSWORD=  
DB_HOST=  
DB_PORT=5432  