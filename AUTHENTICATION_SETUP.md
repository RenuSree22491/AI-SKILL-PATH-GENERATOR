# Authentication & Database Setup - Complete Guide

## ✅ Implementation Complete

The Skill-Path application now features a fully functional authentication system with MongoDB database integration for secure user registration and login.

---

## 📋 What's Been Implemented

### 1. **Backend Authentication (Server)**

#### Database Configuration

- **Database**: MongoDB Atlas (Cloud)
- **Connection**: Configured in `.env` file via `MONGO_URI`
- **Status**: Connected and ready to store user data

#### User Model (`server/models/User.js`)

```javascript
- name: String (required)
- email: String (unique, required)
- password: String (hashed with bcrypt, required)
- careerGoal: String (optional, for personalization)
- knownSkills: Array (optional, user's existing skills)
- createdAt: Date (automatic)
```

#### Authentication Routes (`server/routes/authRoutes.js`)

- **POST `/api/auth/register`** - Register new user
- **POST `/api/auth/login`** - Login existing user

#### Authentication Controller (`server/controllers/authController.js`)

**Register Endpoint:**

- Validates user input (name, email, password)
- Checks if email already exists
- Hashes password using bcrypt
- Saves user to MongoDB
- Returns JWT token and user data
- Response: `201 Created` or `400 Bad Request`

**Login Endpoint:**

- Validates email and password
- Compares password hash
- Returns JWT token if credentials match
- Response: `200 OK` with token or `400 Bad Request` if invalid

### 2. **Frontend Authentication (Client)**

#### Auth Service (`client/src/services/authService.js`)

Now uses real API endpoints instead of dummy data:

```javascript
- authService.register(userData) → POST /api/auth/register
- authService.login(userData) → POST /api/auth/login
```

#### Register Page (`client/src/pages/Register.jsx`)

**Features:**

- Form validation:
  - Name field (required)
  - Email field (required, email format)
  - Password field (min 6 characters)
  - Confirm password matching
- Error handling with helpful messages
- Loading state with spinner
- Link to login page for existing users
- Stores token and user data to localStorage on success

**On Submit:**

1. Validates form data
2. Makes POST request to `/api/auth/register`
3. Stores token in `localStorage.token`
4. Stores user data in `localStorage.user`
5. Navigates to Dashboard on success
6. Shows error message if registration fails (e.g., "User already exists")

#### Login Page (`client/src/pages/Login.jsx`)

**Features:**

- Simple email/password form
- Error handling with smart suggestions
- If "Invalid credentials" error: Shows helpful link to register
- Loading state with spinner
- Link to register page for new users
- Stores token and user data to localStorage on success

**On Submit:**

1. Validates form data
2. Makes POST request to `/api/auth/login`
3. Stores token in `localStorage.token`
4. Stores user data in `localStorage.user`
5. Navigates to Dashboard on success
6. Shows error message if login fails:
   - "Invalid credentials" → Suggests registration
   - Other errors → Shows error message

---

## 🔄 How It Works (User Flow)

### Registration Flow

```
Register Page
    ↓
Fill Form (name, email, password)
    ↓
Click "Create Account"
    ↓
Frontend validates locally
    ↓
POST /api/auth/register
    ↓
Backend checks if email exists
    ↓
Hash password with bcrypt
    ↓
Save user to MongoDB
    ↓
Return JWT token + user object
    ↓
Store in localStorage
    ↓
Navigate to Dashboard
```

### Login Flow

```
Login Page
    ↓
Fill Form (email, password)
    ↓
Click "Sign In"
    ↓
POST /api/auth/login
    ↓
Backend finds user by email
    ↓
Compare password hash
    ↓
If match:
  → Generate JWT token
  → Return token + user object
  ↓
Store in localStorage
    ↓
Navigate to Dashboard

If no match:
  → Return "Invalid credentials"
  ↓
Show error with register link
```

---

## 🧪 Testing the Implementation

### 1. **Test Registration**

```
1. Open http://localhost:3000/register
2. Fill in:
   - Name: John Doe
   - Email: john@example.com
   - Password: password123
   - Confirm Password: password123
3. Click "Create Account"
4. ✅ You should see Dashboard with your profile
```

### 2. **Test Login with New User**

```
1. Clear localStorage (DevTools Console: localStorage.clear())
2. Open http://localhost:3000/login
3. Enter the credentials from step 1:
   - Email: john@example.com
   - Password: password123
4. Click "Sign In"
5. ✅ You should see Dashboard with your profile
```

### 3. **Test Invalid Login**

```
1. Open http://localhost:3000/login
2. Enter:
   - Email: john@example.com
   - Password: wrongpassword
3. Click "Sign In"
4. ❌ You should see "Invalid credentials" error
5. ✅ Error should have a link suggesting to "Register here"
```

### 4. **Test Duplicate Registration**

```
1. Open http://localhost:3000/register
2. Use the same email from first registration: john@example.com
3. Fill in new password
4. Click "Create Account"
5. ❌ You should see "User already exists" error
6. ✅ Error should have a link suggesting to "Sign in here"
```

---

## 📊 Database Structure (MongoDB)

### Users Collection

```json
{
  "_id": "ObjectId",
  "name": "John Doe",
  "email": "john@example.com",
  "password": "$2a$10$...", // Hashed with bcrypt
  "careerGoal": null,
  "knownSkills": [],
  "createdAt": "2026-02-01T..."
}
```

---

## 🔐 Security Features Implemented

1. **Password Hashing**
   - Uses bcrypt with salt rounds: 10
   - Passwords are never stored in plain text
   - Salt is different for each password

2. **JWT Token**
   - Token includes userId
   - Expires in 7 days
   - Signed with JWT_SECRET from environment

3. **Email Uniqueness**
   - Prevents duplicate account registration
   - Case-sensitive (can be made case-insensitive if needed)

4. **Input Validation**
   - Frontend: Basic validation (email format, password length)
   - Backend: Complete validation before database operations

5. **Error Messages**
   - Generic "Invalid credentials" for security
   - Doesn't reveal if email exists or not

---

## 🛠️ Environment Variables

Required in `.env` file:

```
MONGO_URI=mongodb+srv://user:password@cluster.mongodb.net/db-name
JWT_SECRET=your-super-secret-key
PORT=5000
NODE_ENV=development
CLIENT_URL=http://localhost:3000
```

---

## 📂 Key Files

**Backend:**

- `server/models/User.js` - User schema
- `server/controllers/authController.js` - Authentication logic
- `server/routes/authRoutes.js` - Auth endpoints
- `server/config/db.js` - MongoDB connection

**Frontend:**

- `client/src/services/authService.js` - API calls
- `client/src/pages/Register.jsx` - Registration UI
- `client/src/pages/Login.jsx` - Login UI
- `client/src/utils/tokenHelper.js` - Token management

---

## 🚀 What Happens After Login

1. **Token Stored**: JWT token saved to `localStorage.token`
2. **User Data Stored**: User object saved to `localStorage.user`
3. **Dashboard Access**: User can access all dashboard features
4. **Personalization**: Career goal and known skills can be updated
5. **Data Persistence**: All subsequent API calls can access user ID from token

---

## 🔗 Integration Points

All other features now work with real user data:

- **Roadmap Generation**: Uses user's career goal
- **Daily Plan**: Uses user's roadmap
- **Skill Gap**: Uses user's career path
- **Interview Practice**: Uses user's selected skills
- **Progress Tracking**: Saves to user account

---

## ⚠️ Troubleshooting

### MongoDB Connection Error

```
Solution: Check MONGO_URI in .env is correct and MongoDB cluster is accessible
```

### Port Already in Use

```
Solution: Kill process on port 5000 or change PORT in .env
```

### JWT Token Invalid

```
Solution: Clear localStorage and login again
```

### CORS Errors

```
Solution: Ensure server is running on 5000 and client on 3000
Configure CORS_ORIGIN in server if needed
```

---

## ✨ Next Steps (Optional Enhancements)

1. Add email verification
2. Add password reset functionality
3. Add OAuth (Google, GitHub)
4. Add role-based access control
5. Add refresh token mechanism
6. Add 2FA (Two-Factor Authentication)
7. Add user profile update endpoint

---

**Status**: ✅ **FULLY IMPLEMENTED AND READY TO USE**
