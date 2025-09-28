# Job Search Authentication API

A simple Express.js authentication API with email/password authentication using MongoDB and JWT tokens.

## Features

- User registration and login with email/password
- JWT-based authentication (no refresh tokens)
- Password hashing with bcrypt
- Input validation
- MongoDB integration with Mongoose
- CORS configured for localhost and Vercel deployments
- Environment-based configuration

## Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: MongoDB (MongoDB Atlas free cluster)
- **Authentication**: JWT (JSON Web Tokens)
- **Password Hashing**: bcryptjs
- **Validation**: express-validator
- **ODM**: Mongoose

## Prerequisites

- Node.js (v14 or higher)
- MongoDB Atlas account (free cluster)
- npm or yarn package manager

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd job-search-be
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the root directory and add the following:
   ```env
   PORT=5000
   MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/
   JWT_SECRET=your-super-secret-jwt-key-here-make-it-long-and-random
   JWT_EXPIRES_IN=7d
   ```

   **Note**: Replace the MongoDB URI with your actual MongoDB Atlas connection string.

4. **Set up MongoDB Atlas**
   - Create a free account at [MongoDB Atlas](https://www.mongodb.com/atlas)
   - Create a new cluster (free tier)
   - Create a database user
   - Whitelist your IP address
   - Get your connection string and update the `MONGODB_URI` in your `.env` file

## Running the Application

### Development Mode
```bash
npm run dev
```

### Production Mode
```bash
npm start
```

The server will start on `http://localhost:3000` (or the port specified in your `.env` file).

## API Endpoints

### Authentication Routes

#### Register User
- **POST** `/api/auth/register`
- **Body**:
  ```json
  {
    "name": "John Doe",
    "email": "john@example.com",
    "password": "password123"
  }
  ```
- **Response**:
  ```json
  {
    "success": true,
    "message": "User registered successfully",
    "data": {
      "token": "jwt-token-here",
      "user": {
        "id": "user-id",
        "name": "John Doe",
        "email": "john@example.com"
      }
    }
  }
  ```

#### Login User
- **POST** `/api/auth/login`
- **Body**:
  ```json
  {
    "email": "john@example.com",
    "password": "password123"
  }
  ```
- **Response**:
  ```json
  {
    "success": true,
    "message": "Login successful",
    "data": {
      "token": "jwt-token-here",
      "user": {
        "id": "user-id",
        "name": "John Doe",
        "email": "john@example.com"
      }
    }
  }
  ```

#### Get Current User
- **GET** `/api/auth/me`
- **Headers**: `Authorization: Bearer <jwt-token>`
- **Response**:
  ```json
  {
    "success": true,
    "data": {
      "user": {
        "id": "user-id",
        "name": "John Doe",
        "email": "john@example.com"
      }
    }
  }
  ```


### Other Routes

#### Health Check
- **GET** `/api/health`
- **Response**:
  ```json
  {
    "success": true,
    "message": "Job Search API is running!",
    "timestamp": "2023-09-28T10:00:00.000Z"
  }
  ```

#### Root Route
- **GET** `/`
- Shows API information and available endpoints

## Authentication Flow

1. **Register**: User creates an account with name, email, and password
2. **Login**: User logs in with email and password
3. **Token**: Server returns a JWT token valid for 7 days (configurable)
4. **Protected Access**: Include the token in the `Authorization` header as `Bearer <token>` for protected routes

## Security Features

- Passwords are hashed using bcrypt with salt rounds of 12
- JWT tokens are signed with a secret key
- Input validation using express-validator
- Email uniqueness enforcement
- Password minimum length requirement (6 characters)
- CORS enabled for cross-origin requests

## Error Handling

The API returns consistent error responses:

```json
{
  "success": false,
  "message": "Error description",
  "errors": [...] // Optional validation errors array
}
```

## Project Structure

```
job-search-be/
├── config/
│   └── database.js          # MongoDB connection
├── middleware/
│   └── auth.js              # JWT authentication middleware
├── models/
│   └── User.js              # User model with Mongoose
├── routes/
│   └── auth.js              # Authentication routes
├── .env.example             # Environment variables template
├── package.json             # Dependencies and scripts
├── server.js                # Main application file
└── README.md                # This file
```

## Development

### Adding New Protected Routes

If you need to add protected routes in the future:

1. Create your route handler
2. Import the `auth` middleware
3. Apply the middleware to your route:

```javascript
const auth = require('../middleware/auth');

router.get('/your-route', auth, (req, res) => {
  // req.user contains the authenticated user
  res.json({ user: req.user });
});
```

### Environment Variables

- `PORT`: Server port (default: 3000)
- `MONGODB_URI`: MongoDB connection string
- `JWT_SECRET`: Secret key for JWT signing (use a long, random string)
- `JWT_EXPIRES_IN`: Token expiration time (default: 7d)

## License

MIT License
