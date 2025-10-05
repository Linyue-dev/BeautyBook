# 💄 BeautyBook

> A Web-Based Appointment Booking System for Beauty Salons  

[![Node.js](https://img.shields.io/badge/Backend-Node.js-green?logo=node.js)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Framework-Express.js-lightgrey?logo=express)](https://expressjs.com/)
[![React](https://img.shields.io/badge/Frontend-React-blue?logo=react)](https://react.dev/)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-blue?logo=postgresql)](https://www.postgresql.org/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)


## 📘 Project Summary

**BeautyBook** is a web-based appointment management platform designed for beauty salons and service-based stores.  
It enables **store owners** to manage their services and schedules, and allows **clients** to conveniently book, cancel, or reschedule appointments online.

### Core Functions
- **Store Owners**: Create, view, update, and delete services and appointments.  
- **Clients**: Book services, manage their appointments, and view appointment history.


## 👥 Team Members
- **Linyue** 
- **Cuong** 

## 🧩 Technologies & Architecture

| Layer | Technology | Description |
|-------|-------------|-------------|
| **Frontend (View)** | React.js | Dynamic user interface and client-side logic |
| **Backend (Controller)** | Node.js + Express.js | REST API endpoints and business logic |
| **Database (Model)** | PostgreSQL | Persistent data storage |
| **Architecture** | MVC (Model-View-Controller) | Separation of concerns and maintainability |

## 🧠 User Stories

### Service Store Owner
As a salon owner, I want to:
- Create new services.  
- Manually add appointments with client details.  
- View all services and appointments by day/week.  
- Update or delete services and appointments.  
- Log in securely using email or phone number.  

### Client
As a client, I want to:
- Register and log in.  
- Browse available services.  
- Select a date and time to book an appointment.  
- Reschedule or cancel existing appointments.  
- View my past and upcoming bookings.

## 💾 Database Schema

### users
```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name TEXT,
  password TEXT,
  email TEXT UNIQUE,
  phone TEXT
);
```

### services
```sql
CREATE TABLE services (
  id SERIAL PRIMARY KEY,
  name TEXT,
  duration INT, -- in minutes
  price INT
);
```

### appointments
```sql
CREATE TABLE appointments (
  id SERIAL PRIMARY KEY,
  useId INT REFERENCES users(id),
  servicId INT REFERENCES services(id),
  date DATE,
  start_time TIME
);
```

## UI Design

### Admin View
- **Login Page**
- **Dashboard**: Services, Appointments, Clients
- **CRUD** for services and appointments
- **View and manage client list**

### Client View
- **Registration and Login pages**
- **Service list**
- **Appointment scheduling and management**
- **Profile page** to update personal info

## 🧾 API Routes

| Request | Action | Response | Description |
|---------|--------|----------|-------------|
| GET / | | 200 / | Home page |
| GET /services | Controller: getServices | 200 ShowAllService | Retrieve a list of all services. |
| PUT /service/:id | Controller:: updateService | 200 ServiceDetailView | Update details for a specific service |
| PUT /service/:id | Controller:: updateService | 403 ServiceDetailView | Forbidden if trying to edit the service user has not created. |
| POST /services | Controller::makeService | 201 /services/:id | Create a new service. |
| DELETE /service/:id | Controller::deleteService | 204 /services | Delete a service |
| GET /appointments | Controller: getAppointments | 200 ShowAllAppointment | Retrieve a list of all appointments. |
| PUT /appointments/:id | Controller::updateAppointment | 200 AppointmentDetailView | Update specific appointment |
| PUT /appointments/:id | Controller:: updateAppointment | 403 AppointmentDetailView | Forbidden if trying to edit the appointment the user has not created. |
| GET /appointments?date=2025-04-22 | Controller:getAppointments | 200 ShowAllAppointment | Retrieve a list of all appointments for a specific day |
| POST /appointments | Controller::makeAppointment | 201 /appointments/:id | Create a new appointment. |
| DELETE /appointments/:id | Controller::deleteAppointment | 204 /appointments | Delete an appointment |
| GET /user | Controller::readAll | 200 /showAllUsers | Get all users |
| POST /user | Controller::createUser | 201 /UserDetailView | Create new user |
| PUT /user/:id | Controller::updateUser | 200 /UserDetailView | Update user |
| DELETE /user/:id | Controller::deleteUser | 204 /users | Delete user |

## 🎨 UI Draft
Link: https://excalidraw.com/#room=b06d21fea43781f64d17,-a6MHYqiBZ3ZE93rAX5wGA

![Demo 1](public/UI/design_1.png)
![Demo 1](public/UI/design_2.png)
![Demo 1](public/UI/design_3.png)

## 🧪 Test Cases

### Authentication Tests
- Test valid user registration with complete information
- Test registration with weak password combinations (TBD, for future improvement)
- Test duplicate email/phone registration attempts
- Test successful registration with valid data

### Service Management Tests
- Test listing all services
- Test service creation with valid information
- Test service creation with missing fields
- Test service update functionality
- Test service deletion with no associated appointments
- Test service deletion with existing appointments

### Appointment Booking Tests
- Test listing all services for the store owner.
- Test booking with valid service and available time slot
- Test booking attempt for already booked time slot
- Test rescheduling to valid time slot
- Test cancellation of existing appointment

### Input Handling
- **User Registration**: Phone number validation with 11 digits include country code.
- **Appointment Booking Form**:
  - Service selection validation (required field)
  - Date picker with restrictions: No past dates, Only business operating hours, and available time slots only.
  - Form completeness check before submission

### Error Handling Approach
- Provide a descriptive error message below the form field, add color such as red when errors or warning.
- Remain valid.

### Data Integrity Checks
- Service availability verification before booking confirmation
- Database constraint validation.

### Logic Validation
- Prevent double booking of same time slot.
