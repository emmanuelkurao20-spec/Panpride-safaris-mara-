# Panpride Safaris Mara - Setup Guide

## 🎯 Quick Start

### Step 1: Database Setup

1. **Open MySQL Command Line or MySQL Workbench**

2. **Create the database and tables:**
   ```bash
   mysql -u root -p < database/schema.sql
   ```
   Or copy-paste the content of `database/schema.sql` into MySQL client

3. **Verify the database was created:**
   ```sql
   SHOW DATABASES;
   USE panpride_safaris;
   SHOW TABLES;
   ```

### Step 2: Backend Setup

1. **Navigate to backend directory:**
   ```bash
   cd backend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Create `.env` file:**
   ```bash
   # Copy the .env.example or create manually
   ```

4. **Fill in `.env` with your MySQL credentials:**
   ```
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=your_mysql_password
   DB_NAME=panpride_safaris
   DB_PORT=3306
   PORT=5000
   NODE_ENV=development
   JWT_SECRET=panpride_secret_key_2024
   JWT_EXPIRE=7d
   CORS_ORIGIN=http://localhost:3000
   ```

5. **Start the development server:**
   ```bash
   npm run dev
   ```

   You should see:
   ```
   ✅ Database connected successfully!
   🚀 Server is running on port 5000
   Environment: development
   ```

### Step 3: Test the API

Use **Postman**, **Insomnia**, or **cURL** to test:

#### 1. Test Health Check
```bash
curl http://localhost:5000/api/health
```

#### 2. Register a New User
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "John",
    "lastName": "Doe",
    "email": "john@example.com",
    "password": "password123",
    "confirmPassword": "password123",
    "phone": "+254712345678",
    "country": "Kenya"
  }'
```

**Expected Response:**
```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "id": 1,
    "firstName": "John",
    "lastName": "Doe",
    "email": "john@example.com"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

#### 3. Login
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "password123"
  }'
```

#### 4. Get Profile (with token)
Copy the token from login response and use it:
```bash
curl http://localhost:5000/api/auth/profile \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

#### 5. Update Profile
```bash
curl -X PUT http://localhost:5000/api/auth/profile \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -d '{
    "firstName": "Jane",
    "lastName": "Smith",
    "phone": "+254712345679",
    "country": "Tanzania"
  }'
```

## 🐛 Troubleshooting

### Issue: Database Connection Failed

**Solution:**
1. Verify MySQL is running
2. Check DB credentials in `.env`
3. Ensure `panpride_safaris` database exists:
   ```sql
   SHOW DATABASES;
   ```

### Issue: Port 5000 Already in Use

**Solution:**
- Change `PORT` in `.env` to another port (e.g., 5001)
- Or kill the process using port 5000

### Issue: Module Not Found Error

**Solution:**
```bash
npm install
npm install bcryptjs jsonwebtoken mysql2 validator express cors body-parser dotenv
```

### Issue: JWT Token Errors

**Solution:**
- Verify `JWT_SECRET` is set in `.env`
- Ensure token format is: `Authorization: Bearer <token>`
- Check if token has expired

## 📚 Project Structure Explanation

```
backend/
├── config/
│   └── database.js        # MySQL pool configuration
├── models/
│   └── User.js           # User database operations
├── controllers/
│   └── authController.js # Authentication logic
├── middleware/
│   └── authMiddleware.js # JWT verification
├── routes/
│   └── authRoutes.js     # API endpoints
├── server.js             # Express app entry point
├── package.json          # Dependencies
└── .env                  # Configuration (local only)
```

## 🔒 Security Checklist

- [ ] Change `JWT_SECRET` in production
- [ ] Use strong MySQL password
- [ ] Enable HTTPS in production
- [ ] Add rate limiting
- [ ] Validate all inputs
- [ ] Use CORS carefully in production
- [ ] Store `.env` file securely
- [ ] Use environment-specific configs

## 🚀 Next: Frontend Setup

Once backend is working, you can create the React frontend. Let me know when you're ready!

## 📞 Support

If you encounter any issues, check:
1. `.env` file configuration
2. MySQL connection
3. Node.js version compatibility
4. Port availability

---

**Setup Complete! You're ready to develop. 🎉**
