# Appointments App

A Frappe 15 app for managing clinics, doctors, and appointments with queue management.

## Features
- Manage clinics, doctors, and shifts
- Appointment queue system
- Dashboard for appointment analytics
- REST API endpoints (extendable)

## Installation
From your bench directory:
```bash
cd ~/frappe-bench
bench get-app appointments_app https://github.com/your-username/appointments_app.git
bench --site your-site.localhost install-app appointments_app
Development
To run in developer mode:

bash
Copy code
cd ~/frappe-bench
bench start
API Usage
Example API (after login with token or session):

http
Copy code
GET /api/resource/Appointment
License
MIT License