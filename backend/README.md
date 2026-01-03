# Smart Blood Bank Management System - Backend

FastAPI-based backend for a Smart Blood Bank Management System with ML capabilities.

## Project Structure

This backend follows a modular architecture with clear separation of concerns:

- **Routers**: Handle HTTP requests and responses
- **Services**: Contain business logic
- **Models**: SQLAlchemy ORM models for database
- **Schemas**: Pydantic models for validation
- **ML**: Machine learning models for predictions
- **Utils**: Shared utilities and helpers

See [STRUCTURE.md](STRUCTURE.md) for complete directory tree and file purposes.

## Features

- **User Management**: Role-based authentication (Admin, Donor, Hospital)
- **Donor Management**: Complete CRUD operations for donor profiles
- **Hospital Management**: Hospital registration and profile management
- **Blood Inventory**: FIFO-based blood inventory management
- **Blood Requests**: Hospital blood request processing and approval
- **Emergency SOS**: Emergency blood request alerts and donor matching
- **Dashboard**: Role-specific dashboards with statistics
- **ML Models**: 
  - Donor eligibility prediction
  - Blood demand forecasting
  - Donor recommendation system

## Technology Stack

- **Framework**: FastAPI
- **Database**: SQLAlchemy ORM (supports PostgreSQL, MySQL, SQLite)
- **Authentication**: JWT (JSON Web Tokens)
- **Validation**: Pydantic
- **Machine Learning**: scikit-learn, pandas, numpy

## Setup Instructions

### Prerequisites

- Python 3.8+
- pip

### Installation

1. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Configure environment variables:
```bash
cp .env.example .env
# Edit .env with your configuration
```

4. Run the application:
```bash
uvicorn main:app --reload
```

The API will be available at `http://localhost:8000`

### API Documentation

Once running, access the interactive API documentation:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## Project Architecture

### Layered Architecture

1. **Router Layer** (`app/routers/`)
   - Handles HTTP requests
   - Input validation
   - Response formatting

2. **Service Layer** (`app/services/`)
   - Business logic
   - Data processing
   - ML model integration

3. **Data Layer** (`app/models/`, `app/database/`)
   - Database models
   - Database connections
   - Data persistence

4. **Schema Layer** (`app/schemas/`)
   - Request/response validation
   - Data serialization

### Key Components

- **Authentication**: JWT-based authentication with role-based access control
- **FIFO Logic**: First-In-First-Out blood inventory management
- **ML Integration**: ML models for eligibility, forecasting, and recommendations
- **Emergency System**: Priority handling for emergency blood requests

## API Endpoints

### Authentication
- `POST /auth/register` - User registration
- `POST /auth/login` - User login (returns JWT token)
- `POST /auth/refresh` - Refresh JWT token

### Donor Management
- `GET /donors/` - List all donors
- `GET /donors/{id}` - Get donor details
- `POST /donors/` - Create donor profile
- `PUT /donors/{id}` - Update donor profile
- `DELETE /donors/{id}` - Delete donor profile

### Hospital Management
- `GET /hospitals/` - List all hospitals
- `GET /hospitals/{id}` - Get hospital details
- `POST /hospitals/` - Register hospital
- `PUT /hospitals/{id}` - Update hospital details

### Blood Inventory
- `GET /inventory/` - Get inventory status
- `POST /inventory/add` - Add blood to inventory
- `PUT /inventory/update` - Update inventory

### Blood Requests
- `GET /requests/` - List blood requests
- `POST /requests/` - Create blood request
- `PUT /requests/{id}/approve` - Approve request
- `PUT /requests/{id}/reject` - Reject request

### Emergency SOS
- `POST /emergency/sos` - Create emergency request
- `GET /emergency/donors` - Get matching donors

### Dashboard
- `GET /dashboard/admin` - Admin dashboard
- `GET /dashboard/donor` - Donor dashboard
- `GET /dashboard/hospital` - Hospital dashboard

## Development Guidelines

### Code Structure
- Keep routers thin - delegate logic to services
- All business logic should be in service layer
- Use Pydantic schemas for all API inputs/outputs
- Use custom exceptions for error handling
- Follow consistent naming conventions

### Database
- Use Alembic for database migrations
- Always use async database operations where possible
- Implement proper indexing for performance

### Testing
- Write unit tests for all services
- Test API endpoints with pytest
- Use test database for integration tests

### Security
- Never commit .env files
- Use environment variables for secrets
- Implement proper input validation
- Use HTTPS in production
- Implement rate limiting

## Contributing

1. Create a feature branch
2. Make your changes
3. Write/update tests
4. Submit a pull request

## License

[Your License Here]

## Contact

[Your Contact Information]
