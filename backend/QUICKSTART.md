# Quick Start Guide - Smart Blood Bank Backend

## 🚀 Getting Started in 5 Minutes

### Step 1: Navigate to Backend Directory
```bash
cd backend
```

### Step 2: Create Virtual Environment
```bash
# Create virtual environment
python -m venv venv

# Activate it
# On Linux/Mac:
source venv/bin/activate
# On Windows:
# venv\Scripts\activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Configure Environment
```bash
# Copy environment template
cp .env.example .env

# Edit .env file with your settings
nano .env  # or use your preferred editor
```

### Step 5: Run the Application
```bash
# Development mode with auto-reload
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### Step 6: Access the API
- **Application**: http://localhost:8000
- **API Documentation (Swagger)**: http://localhost:8000/docs
- **API Documentation (ReDoc)**: http://localhost:8000/redoc

---

## 📁 Project Structure at a Glance

```
backend/
├── main.py              # Start here - App entry point
├── app/
│   ├── routers/         # API endpoints
│   ├── services/        # Business logic
│   ├── models/          # Database models
│   ├── schemas/         # Request/response validation
│   ├── database/        # Database connection
│   ├── ml/              # Machine learning models
│   └── utils/           # Helper functions
└── tests/               # Unit tests
```

---

## 🔧 Essential Files to Configure

### 1. `.env` (Environment Variables)
Create from `.env.example` and configure:
- Database connection string
- JWT secret key
- CORS origins
- Other application settings

### 2. `requirements.txt` (Dependencies)
Key dependencies to add:
```
fastapi
uvicorn[standard]
sqlalchemy
pydantic
python-jose[cryptography]
passlib[bcrypt]
python-multipart
python-dotenv
psycopg2-binary  # For PostgreSQL
# Add ML libraries as needed
scikit-learn
pandas
numpy
```

### 3. `main.py` (Application Entry)
Register all routers:
```python
from fastapi import FastAPI
from app.routers import auth, donor, hospital, inventory, blood_request, emergency_sos, dashboard

app = FastAPI(title="Smart Blood Bank API")

# Register routers
app.include_router(auth.router)
app.include_router(donor.router)
# ... register other routers
```

---

## 💾 Database Setup

### Option 1: SQLite (Development)
```python
# In app/config.py
DATABASE_URL = "sqlite:///./blood_bank.db"
```

### Option 2: PostgreSQL (Production)
```python
# In app/config.py
DATABASE_URL = "postgresql://user:password@localhost/bloodbank"
```

### Create Tables
```bash
# After implementing models
python -c "from app.database.db import Base, engine; Base.metadata.create_all(bind=engine)"
```

---

## 🔐 Authentication Flow

1. **Register User** → `POST /auth/register`
2. **Login** → `POST /auth/login` (returns JWT token)
3. **Use Token** → Include in header: `Authorization: Bearer <token>`

---

## 🧪 Running Tests

```bash
# Install pytest
pip install pytest pytest-asyncio httpx

# Run all tests
pytest

# Run specific test file
pytest tests/test_auth.py

# Run with coverage
pytest --cov=app tests/
```

---

## 📊 Development Workflow

### 1. Implement Models
Start with `app/models/user.py`:
```python
from sqlalchemy import Column, Integer, String
from app.database.db import Base

class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True)
    email = Column(String, unique=True)
    # Add other fields
```

### 2. Create Schemas
Then `app/schemas/user_schema.py`:
```python
from pydantic import BaseModel, EmailStr

class UserCreate(BaseModel):
    email: EmailStr
    password: str
```

### 3. Implement Services
Business logic in `app/services/auth_service.py`:
```python
def create_user(user_data):
    # Business logic here
    pass
```

### 4. Create Routers
API endpoints in `app/routers/auth.py`:
```python
from fastapi import APIRouter

router = APIRouter(prefix="/auth", tags=["Authentication"])

@router.post("/register")
async def register():
    # Endpoint logic
    pass
```

### 5. Register Router
In `main.py`:
```python
from app.routers import auth
app.include_router(auth.router)
```

---

## 🎯 Key Endpoints to Implement First

### Priority 1: Authentication
- `POST /auth/register` - User registration
- `POST /auth/login` - User login

### Priority 2: Core Features
- `POST /donors/` - Register donor
- `POST /hospitals/` - Register hospital
- `GET /inventory/` - View inventory

### Priority 3: Main Features
- `POST /requests/` - Create blood request
- `POST /emergency/sos` - Emergency alert
- `GET /dashboard/` - Dashboard data

---

## 🐛 Common Issues & Solutions

### Issue 1: Module Not Found
```bash
# Make sure you're in the backend directory
cd backend
# And virtual environment is activated
source venv/bin/activate
```

### Issue 2: Database Connection Error
- Check DATABASE_URL in .env
- Ensure database server is running
- Verify credentials

### Issue 3: Import Errors
- Ensure all `__init__.py` files exist
- Check Python path
- Verify package structure

---

## 📚 Useful Commands

```bash
# Format code
black app/

# Lint code
flake8 app/

# Type checking
mypy app/

# Generate requirements
pip freeze > requirements.txt

# Run in production mode
gunicorn main:app -w 4 -k uvicorn.workers.UvicornWorker
```

---

## 🔗 Helpful Resources

- **FastAPI Docs**: https://fastapi.tiangolo.com/
- **SQLAlchemy Docs**: https://docs.sqlalchemy.org/
- **Pydantic Docs**: https://docs.pydantic.dev/

---

## 🎓 Learning Path

1. **Day 1-2**: Set up environment, implement auth
2. **Day 3-4**: Create donor and hospital models
3. **Day 5-6**: Build inventory management
4. **Day 7-8**: Implement blood requests
5. **Day 9-10**: Add ML features
6. **Day 11-12**: Testing and deployment

---

## 💡 Pro Tips

1. **Use Type Hints**: Makes code more maintainable
2. **Write Tests Early**: Easier to catch bugs
3. **Use Async/Await**: Better performance
4. **Log Everything**: Easier debugging
5. **Document APIs**: Use FastAPI's automatic docs

---

## 🤝 Need Help?

- Check README.md for detailed documentation
- See STRUCTURE.md for file organization
- Review PROJECT_SUMMARY.md for complete overview

---

## ✅ Checklist for First Implementation

- [ ] Set up virtual environment
- [ ] Install dependencies
- [ ] Configure .env file
- [ ] Implement User model
- [ ] Create authentication endpoints
- [ ] Test login/register flow
- [ ] Implement first CRUD endpoint
- [ ] Write first test
- [ ] Generate API documentation
- [ ] Deploy locally

---

**Ready to code? Start with `main.py` and `app/routers/auth.py`!** 🚀
