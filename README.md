# Kaspi ACE — B2B Food Procurement Platform

A web and mobile platform that connects food suppliers with business buyers (restaurants, cafés, shops) in Kazakhstan: verified buyer–supplier links, a live pricing catalog, bulk ordering, real-time chat and complaint handling.

Team project for the Software Engineering course (CSCI 361) at Nazarbayev University, built in 8 days (November 2025).

**Stack:** Django + Django REST Framework, JWT auth (SimpleJWT), Django Channels (WebSockets), PostgreSQL · React + Vite · Flutter

## My contributions — Sanzhar Ussin (backend & frontend)

- **Backend (Django REST Framework):** REST APIs for users and roles, suppliers, products, orders and complaints; JWT authentication and role-based permissions
- **Real-time chat:** WebSocket consumers with Django Channels
- **Frontend (React):** role-based dashboards for owners, managers, sales and consumers; login, orders, supplier list, link requests, complaints and chat screens

## Features

- Roles: supplier owner, manager, sales representative, consumer (buyer)
- Buyers send link requests to suppliers; suppliers approve verified partners
- Product catalog with live prices, search, cart and bulk orders
- Real-time chat between buyers and supplier staff
- Complaint creation and escalation flow
- Mobile app (Flutter) for buyers

## Project structure

```
backend/   Django project: users, suppliers, products, orders, chat, complaint
frontend/  React + Vite web app
mobile/    Flutter app
```

## Run locally

Backend:
```bash
cd backend
cp .env.example .env        # fill in your PostgreSQL credentials
pip install django djangorestframework djangorestframework-simplejwt channels psycopg2-binary
python manage.py migrate
python manage.py runserver
```

Frontend:
```bash
cd frontend
npm install
npm run dev
```

Mobile:
```bash
cd mobile
flutter pub get
flutter run
```

## Team

Built together with Richen Shuiz and teammates. Original repository: https://github.com/rihen-shuiz/kaspi-final-project — licensed under MIT (see `LICENSE`).
