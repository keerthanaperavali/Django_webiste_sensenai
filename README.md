# Sensen Security 

## Overview
Sensen Security is a Django web application for security awareness and programming assessments. It supports both user and admin views, enabling learning, assessment, management, and progress tracking.

## Features

### User View
- Dashboard shows progress, completed assessments, and recent results.
- Attempt assessments: Python, Web Development, NoSQL, Machine Learning, HTML/CSS.
- Instant result: score, time, pass/fail, correct answers.
- Profile management: edit info, reset password.
- Access security tutorials: GDPR, Cybersecurity, Django basics, Backend web. Track tutorial progress.

### Admin View
- Admin dashboard summarizes total users, assessments, pass rates, top results, user growth with charts.
- Manage users: view/edit user details, reset passwords, add users.
- Monitor assessments: status, user performance, pending actions.
- Upload CSV: import data by CSV type, with format guidance.

### Key Concepts
- Security awareness focus.
- Assessments provide instant feedback and statistics.
- Track progress for users and admins.

## Setup Instructions

1. Clone Repository

2. Install Dependencies
  ```bash
   pip install -r requirements.txt
```
3. Migrate Database
  ```bash
python manage.py migrate
```
4. Run Server
  ```bash
python manage.py runserver
```
5. Access Portal
- User: `http://127.0.0.1:8000/`
- Admin: `http://127.0.0.1:8000/admin/`

## To create a new superuser (admin user),, use the following command in your terminal:
  ```bash
python manage.py createsuperuser
```

## Screenshots
**User View**
<img width="1895" height="918" alt="Screenshot 2025-10-07 235150" src="https://github.com/user-attachments/assets/1e8027de-62c5-44a0-b15e-7b6f641d9a34" />
<img width="1882" height="914" alt="Screenshot 2025-10-07 235244" src="https://github.com/user-attachments/assets/fc27ab9f-3700-4478-8823-df8eff2dd2cb" />
<img width="1883" height="920" alt="Screenshot 2025-10-07 235207" src="https://github.com/user-attachments/assets/daf31331-6b7f-464e-8389-2dac2664dc75" />

**Admin View**
<img width="1882" height="917" alt="Screenshot 2025-09-23 211545" src="https://github.com/user-attachments/assets/8ce9439b-c398-4a1e-98dd-bac4b1f6e2ed" />
<img width="1911" height="921" alt="Screenshot 2025-09-23 212219" src="https://github.com/user-attachments/assets/aae47965-a4d1-415e-aa72-86515513a211" />
<img width="1901" height="916" alt="Screenshot 2025-09-23 211727" src="https://github.com/user-attachments/assets/d2fe59ba-1144-42c8-b66f-28f390cfa5eb" />
