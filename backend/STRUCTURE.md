# Smart Blood Bank Management System - Backend Structure

## Complete Directory Tree

```
backend/
│
├── main.py                          # FastAPI application entry point
├── requirements.txt                 # Python dependencies list
├── .env.example                     # Environment variables template
├── .gitignore                       # Git ignore configuration
│
├── app/                             # Main application package
│   ├── __init__.py                  # App package initialization
│   ├── config.py                    # Database config, environment variables
│   │
│   ├── database/                    # Database layer
│   │   ├── __init__.py
│   │   └── db.py                    # SQLAlchemy connection, session management
│   │
│   ├── models/                      # SQLAlchemy ORM models
│   │   ├── __init__.py
│   │   ├── user.py                  # User base model
│   │   ├── donor.py                 # Donor model
│   │   ├── hospital.py              # Hospital model
│   │   ├── blood_inventory.py       # Blood inventory model
│   │   ├── blood_request.py         # Hospital blood request model
│   │   └── donation_history.py      # Donation history model
│   │
│   ├── schemas/                     # Pydantic schemas
│   │   ├── __init__.py
│   │   ├── user_schema.py           # User request/response schemas
│   │   ├── donor_schema.py          # Donor schemas
│   │   ├── hospital_schema.py       # Hospital schemas
│   │   ├── blood_inventory_schema.py # Inventory schemas
│   │   ├── blood_request_schema.py  # Request schemas
│   │   └── auth_schema.py           # JWT token schemas
│   │
│   ├── routers/                     # API endpoints
│   │   ├── __init__.py
│   │   ├── auth.py                  # JWT login, token generation
│   │   ├── donor.py                 # Donor CRUD endpoints
│   │   ├── hospital.py              # Hospital CRUD endpoints
│   │   ├── inventory.py             # Blood inventory endpoints
│   │   ├── blood_request.py         # Hospital blood request endpoints
│   │   ├── emergency_sos.py         # Emergency SOS endpoints
│   │   └── dashboard.py             # Dashboard endpoints for all roles
│   │
│   ├── services/                    # Business logic layer
│   │   ├── __init__.py
│   │   ├── auth_service.py          # JWT token generation, verification
│   │   ├── donor_service.py         # Donor business logic
│   │   ├── hospital_service.py      # Hospital business logic
│   │   ├── inventory_service.py     # Blood inventory FIFO logic
│   │   ├── blood_request_service.py # Request processing logic
│   │   ├── emergency_service.py     # Emergency SOS logic
│   │   └── dashboard_service.py     # Dashboard data aggregation
│   │
│   ├── ml/                          # Machine Learning models
│   │   ├── __init__.py
│   │   ├── donor_eligibility.py     # ML model for donor eligibility
│   │   ├── demand_forecast.py       # ML model for blood demand forecasting
│   │   ├── donor_recommendation.py  # ML model for donor recommendation
│   │   └── ml_utils.py              # Shared ML utilities
│   │
│   └── utils/                       # Utility functions
│       ├── __init__.py
│       ├── exceptions.py            # Custom exceptions
│       ├── jwt_utils.py             # JWT helper functions
│       ├── validators.py            # Input validation functions
│       ├── constants.py             # App-wide constants, blood types, etc.
│       ├── decorators.py            # Role-based access control decorators
│       └── helpers.py               # Common helper functions
│
└── tests/                           # Unit tests
    ├── __init__.py
    ├── test_auth.py                 # Authentication tests
    ├── test_donor.py                # Donor tests
    ├── test_hospital.py             # Hospital tests
    └── test_inventory.py            # Inventory tests
```

## File Purposes

### Root Level Files

- **main.py**: FastAPI application entry point where the app instance is created and all routers are registered
- **requirements.txt**: List of all Python dependencies needed for the project
- **.env.example**: Template file showing required environment variables (copy to .env)
- **.gitignore**: Git ignore patterns for Python, virtual environments, etc.

### app/ Directory

Main application package containing all business logic and API code.

#### app/database/
- **db.py**: Database connection setup, SQLAlchemy engine, and session management

#### app/models/
SQLAlchemy ORM models representing database tables:
- **user.py**: Base user model for authentication
- **donor.py**: Donor information and profile
- **hospital.py**: Hospital registration and details
- **blood_inventory.py**: Blood stock management
- **blood_request.py**: Hospital blood requests
- **donation_history.py**: Track donation records

#### app/schemas/
Pydantic schemas for request/response validation:
- **user_schema.py**: User-related schemas
- **donor_schema.py**: Donor registration and update schemas
- **hospital_schema.py**: Hospital registration and update schemas
- **blood_inventory_schema.py**: Inventory management schemas
- **blood_request_schema.py**: Blood request schemas
- **auth_schema.py**: Authentication and JWT token schemas

#### app/routers/
FastAPI router endpoints:
- **auth.py**: Login, registration, token endpoints
- **donor.py**: Donor CRUD operations
- **hospital.py**: Hospital CRUD operations
- **inventory.py**: Blood inventory management
- **blood_request.py**: Blood request handling
- **emergency_sos.py**: Emergency blood requests
- **dashboard.py**: Dashboard data and statistics

#### app/services/
Business logic layer (called by routers):
- **auth_service.py**: Authentication and token management
- **donor_service.py**: Donor operations logic
- **hospital_service.py**: Hospital operations logic
- **inventory_service.py**: Inventory FIFO logic
- **blood_request_service.py**: Request processing
- **emergency_service.py**: Emergency handling
- **dashboard_service.py**: Dashboard data aggregation

#### app/ml/
Machine learning models:
- **donor_eligibility.py**: Predict donor eligibility
- **demand_forecast.py**: Forecast blood demand
- **donor_recommendation.py**: Recommend donors for requests
- **ml_utils.py**: Shared ML utilities

#### app/utils/
Utility functions and helpers:
- **exceptions.py**: Custom application exceptions
- **jwt_utils.py**: JWT encoding/decoding helpers
- **validators.py**: Input validation functions
- **constants.py**: Application constants (blood types, roles, etc.)
- **decorators.py**: Role-based access control
- **helpers.py**: Common utility functions

### tests/ Directory

Unit tests for the application:
- **test_auth.py**: Test authentication endpoints
- **test_donor.py**: Test donor operations
- **test_hospital.py**: Test hospital operations
- **test_inventory.py**: Test inventory management

---

## Notes

- All files contain only structure comments, no implementation code
- Each `__init__.py` file marks directories as Python packages
- Follow FastAPI best practices with separation of concerns
- Services layer contains business logic separate from routing
- ML models are isolated in their own module
- Utilities provide reusable functions across the application
