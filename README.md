# Full-Stack Flask Blog

**Live Demo:** https://onrender.com

A multi-user blog built with Flask, SQLAlchemy, Flask-Login, Bootstrap 5, and PostgreSQL.

## Local Setup
1. Clone the repository:
   ```bash
   git clone https://github.com
   cd flask-blog
   ```
2. Create and activate a virtual environment, then install dependencies:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Set environment variables (`FLASK_KEY` and optional `DB_URI`) and run:
   ```bash
   python main.py
   ```

## Render Deployment Steps (Future Reference)
1. Ensure `requirements.txt` is saved in **UTF-8** encoding and includes `gunicorn` and `psycopg2-binary`.
2. Create a PostgreSQL database on Render and copy its **Internal Database URL**.
3. Create a new **Web Service** on Render connected to this repository:
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `gunicorn main:app`
4. Under **Environment**, add:
   - `PYTHON_VERSION` = `3.11.11`
   - `FLASK_KEY` = `<your-secret-key>`
   - `DB_URI` = `<your-render-postgres-internal-url>`
