# CampusCare – Smart Campus Complaint & Maintenance Management System

## Technology
Python 3.10+, Flask, SQLite, HTML, CSS, Jinja templates. One dependency: Flask.

## Run on Windows
1. Install Python 3.10 or later and select "Add Python to PATH".
2. Extract this folder.
3. Double-click `run_windows.bat`, or open Command Prompt here and run:
   `python -m pip install -r requirements.txt`
   `python app.py`
4. Open `http://127.0.0.1:5000` in a browser.

## Demo accounts
- Administrator: admin@campuscare.local / admin123
- Maintenance staff: staff@campuscare.local / staff123
- Student: student@campuscare.local / student123

## Typical demonstration
1. Log in as the demo student and create a complaint.
2. Log in as administrator in another browser/private window; open the complaint queue and assign the complaint to Maintenance Staff.
3. Log in as staff; open the assigned complaint and update status to In Progress, then Resolved with a resolution note.
4. Log back in as the student and submit feedback.
5. Log in as admin and view Reports / Users.

## Database
SQLite database is created automatically at `instance/campuscare.db` on first run. To reset all demo data, stop the server and delete this file; restart the application. The three demo accounts will be recreated.

## Important academic and security note
This is an academic prototype. For a production deployment, use password hashing, CSRF protection, secure session configuration, input/rate limiting, HTTPS, backups, access-control review, audit logging, and secure file-upload handling. This version intentionally does not implement image upload; complaint descriptions and locations are supported. Do not expose the demo accounts to the public internet.
