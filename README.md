# 🚌 Travels Backend – Bus Booking REST API

## 📌 Project Overview

The **Travels Backend** is a bus travel booking application developed using Python, Django, and Django REST Framework (DRF). It provides REST APIs for user registration, authentication, bus management, seat availability, and booking management.

The application allows users to access bus information, book available seats, and retrieve their booking details through API endpoints.

## 🎯 Project Objectives

- Develop RESTful APIs using Django REST Framework.
- Implement user registration and token-based authentication.
- Manage bus and seat information.
- Handle seat booking operations.
- Store and retrieve booking details.
- Use Django models and serializers to manage application data.
- Test API endpoints using Postman.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Backend Framework:** Django
- **API Framework:** Django REST Framework
- **Database:** SQLite
- **Authentication:** Django REST Framework Token Authentication
- **API Testing:** Postman
- **Development Tools:** VS Code, Git, GitHub

## ✨ Key Features

### 1. User Authentication
- User registration.
- User login.
- Token-based authentication for API requests.

### 2. Bus Management
- Create and manage bus records.
- Retrieve bus details.
- Update and delete bus information.
- View available bus information through API endpoints.

### 3. Seat Management
- Maintain seat information for buses.
- Track seat booking status.
- Automatically create seats when a bus is created using Django signals.

### 4. Booking Management
- Book a seat through a REST API.
- Check seat availability before booking.
- Store booking information in the database.
- Retrieve bookings associated with a user.

## 🏗️ Project Architecture

The project follows Django's Model–View–Serializer architecture.

- **Models:** Define the database structure for buses, seats, and bookings.
- **Serializers:** Convert model data into API responses and validate incoming data.
- **Views:** Process API requests and implement application logic.
- **URLs:** Map API endpoints to their corresponding views.
- **Signals:** Automate seat creation when a bus record is created.
- **Database:** SQLite stores application data.

## 📂 Project Structure

```text
Travels-backend-project/
│
├── manage.py
├── db.sqlite3
│
├── travels/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── bookings/
│   ├── models.py
│   ├── views.py
│   ├── serializers.py
│   ├── urls.py
│   ├── signals.py
│   ├── admin.py
│   └── apps.py
│
└── README.md
```

## 🔗 API Endpoints

The following endpoints are defined or intended by the project routes. Replace example IDs with actual database IDs.

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/api/register/` | Register a new user |
| POST | `/api/login/` | Authenticate a user |
| GET | `/api/buses/` | Retrieve bus information |
| POST | `/api/buses/` | Create a bus |
| GET | `/api/buses/1/` | Retrieve a bus by ID |
| PUT/PATCH | `/api/buses/1/` | Update bus details |
| DELETE | `/api/buses/1/` | Delete a bus |
| POST | `/api/booking/` | Create a seat booking |
| GET | `/api/user/1/bookings/` | Retrieve a user's bookings |

**Note:** These routes describe the project's API structure; verify each endpoint after correcting the code and running the application.

## ⚙️ Installation and Setup

### Prerequisites

Install the following:

- Python 3.10 or a compatible version
- pip
- Git
- Postman (for API testing)

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Travels-backend-project.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Travels-backend-project
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
pip install django djangorestframework
```

### Step 5: Check the Project

```bash
python manage.py check
```

Resolve any reported errors before proceeding.

### Step 6: Apply Database Migrations

```bash
python manage.py migrate
```

### Step 7: Start the Development Server

```bash
python manage.py runserver
```

The development server will run at:

`http://127.0.0.1:8000/`

Use Postman to send requests to the API endpoints.

## 🧪 API Testing with Postman

Test the API endpoints using the appropriate HTTP methods.

1. Register a user using the registration endpoint.
2. Log in to obtain an authentication token.
3. Include the token in the request headers when authentication is required.
4. Retrieve the available bus information.
5. Create a bus and verify that seats are generated.
6. Attempt to book an available seat.
7. Retrieve the user's booking records.
8. Test invalid inputs and unavailable seats to check error handling.

For token-authenticated requests, use the header:

```http
Authorization: Token YOUR_AUTH_TOKEN
```

## 📚 Concepts Demonstrated

- Python programming
- Django application development
- REST API design
- Django ORM and database relationships
- Serializers and request validation
- Token-based authentication
- Django signals
- CRUD operations
- API testing and debugging

## 🔒 Security and Future Improvements

- Apply appropriate authentication and permissions to protected endpoints.
- Prevent duplicate bookings with transaction-safe database operations.
- Add input validation and consistent API error responses.
- Move sensitive settings into environment variables.
- Disable debug mode in production.
- Add automated unit and integration tests.
- Consider PostgreSQL for production database requirements.
- Add API documentation using Swagger or OpenAPI.
- Implement search and filtering for buses, routes, and departure times.


**Technical Skills:** Python, Django, Django REST Framework, SQL, SQLite, REST APIs, Git, GitHub, Postman, Postgre SQL

## 🏁 Conclusion

The Travels Backend project demonstrates the development of a bus booking backend using Python, Django, and Django REST Framework. It covers REST API development, database modeling, authentication, seat management, and booking workflows.

The project provides a foundation for building a complete travel booking application with a frontend interface and additional production-ready features.

---

⭐ If you find this project useful, consider giving the repository a star.
