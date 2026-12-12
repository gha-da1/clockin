# Clockin – Employee Management & Time-Tracking Platform

**Clockin** is a full-stack web application developed as a university capstone project (*Projet de Fin d'Études*) at Université Constantine 2 – Abdelhamid Mehri. It streamlines employee attendance tracking and workforce administration using modern web technologies and multi-modal verification.

## Key Features
- **Multi-Modal Attendance Tracking:** Clock-in and clock-out workflows supporting **QR codes**, **facial recognition** verification.
- **Role-Based Access Control (RBAC):** Dedicated dashboards and permissions for **Employees** and **Administrators**.
- **REST API Architecture:** Secure communication between the frontend client and backend services, including user authentication and session management.
- **Responsive Interface:** Clean, modern UI designed for desktop and tablet terminals.

## Tech Stack
- **Frontend:** Next.js, React, TypeScript, Tailwind CSS
- **Backend:** Python, Django, Django REST Framework (REST APIs)
- **Database:** MySQL / SQL

## My Role & Contributions
- Led frontend architecture and UI implementation for both employee and administrator portals using **Next.js**, **React**, **TypeScript**, and **Tailwind CSS**.
- Integrated **REST APIs** with the Python/Django backend and implemented authentication and role-based access workflows.
- Built frontend modules for **QR-code** and **facial-recognition** attendance check-ins.

## Getting Started (Local Setup)

### Prerequisites
- Node.js (v18+)
- Python (3.10+)

### Frontend Setup
```bash
# Install dependencies
npm install

# Run the development server
npm run dev

### Backend Setup
```bash
# Install Python dependencies
pip install -r requirements.txt

# Run migrations and start the server
python manage.py migrate
python manage.py runserver
```

## Author
- **Ghada Touil**
