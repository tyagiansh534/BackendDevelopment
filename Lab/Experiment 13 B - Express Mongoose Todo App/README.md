# Experiment 13 B: Express + Mongoose User Registration, Login & Todo App

**Course Outcome:** Build full user authentication, JWT authorization, and MongoDB document relationships.  
**Author:** Ansh Tyagi (SAP ID: 590014867)

---

## 1. Overview
This experiment implements a full-featured backend with **Express.js**, **Mongoose (MongoDB)**, and **JWT authentication**:
- **Mongoose Schema & Models**:
  - `User`: Username, email, hashed password (using `bcryptjs` pre-save hook), and instance method `comparePassword`.
  - `Todo`: Linked to user (`ref: 'User'`), title, description, priority (`low`, `medium`, `high`), completed flag, and timestamps.
- **Authentication Routes (`/api/auth`)**:
  - `POST /register`: Registers user, hashes password, returns JWT token.
  - `POST /login`: Validates credentials, returns JWT token.
- **Protected Todo CRUD Routes (`/api/todos`)**:
  - Uses JWT verification middleware `middleware/auth.js`.
  - `GET /api/todos`: Fetch user's todos.
  - `POST /api/todos`: Create a new todo.
  - `GET /api/todos/:id`: Retrieve single todo.
  - `PUT /api/todos/:id`: Update completion status, title, priority.
  - `DELETE /api/todos/:id`: Remove todo.

---

## 2. Directory Structure
```
Experiment 13 B - Express Mongoose Todo App/
├── config/
│   └── db.js            # Mongoose MongoDB connection
├── models/
│   ├── User.js          # User schema with bcrypt pre-save hook
│   └── Todo.js          # Todo schema with User relation
├── middleware/
│   └── auth.js          # JWT header extraction and verification
├── routes/
│   ├── auth.js          # Registration and Login routes
│   └── todos.js         # Protected Todo CRUD endpoints
├── server.js            # Main Express entry point
├── package.json
├── .env.example
└── README.md
```

---

## 3. How to Run

### Install Dependencies
```bash
npm install
```

### Start Server
```bash
npm start
```
Server runs at `http://localhost:3000`.

---

## 💻 Source Code

### `.env.example`
```env
MONGODB_URI=mongodb://localhost:27017/todoapp
JWT_SECRET=super_secret_jwt_key_590014867
PORT=3000
```

### `package.json`
```json
{
  "name": "experiment-13-b-todo-app",
  "version": "1.0.0",
  "description": "Experiment 13 B - Express + Mongoose User Registration, Login & Todo List",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "bcryptjs": "^2.4.3",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "jsonwebtoken": "^9.0.2",
    "mongoose": "^8.3.1"
  }
}
```

### `server.js`
```javascript
require('dotenv').config();
const express = require('express');
const connectDB = require('./config/db');

const app = express();

// Connect to MongoDB
connectDB();

// Middleware
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Routes
app.use('/api/auth', require('./routes/auth'));
app.use('/api/todos', require('./routes/todos'));

app.get('/', (req, res) => {
  res.json({
    message: 'Express + Mongoose User Registration, Login & Todo API is running...',
    author: 'Ansh Tyagi (SAP ID: 590014867)',
    endpoints: {
      auth: ['POST /api/auth/register', 'POST /api/auth/login'],
      todos: ['GET /api/todos', 'POST /api/todos', 'GET /api/todos/:id', 'PUT /api/todos/:id', 'DELETE /api/todos/:id']
    }
  });
});

app.get('/health', (req, res) => {
  res.json({ status: 'healthy', timestamp: new Date().toISOString() });
});

const PORT = process.env.PORT || 3000;
if (require.main === module) {
  app.listen(PORT, () => {
    console.log(`🚀 Server running on port ${PORT}`);
  });
}

module.exports = app;
```

### `config/db.js`
```javascript
const mongoose = require('mongoose');

const connectDB = async () => {
  try {
    const mongoUri = process.env.MONGODB_URI || 'mongodb://localhost:27017/todoapp';
    const conn = await mongoose.connect(mongoUri);
    console.log(`MongoDB Connected: ${conn.connection.host}`);
  } catch (error) {
    console.error(`MongoDB Connection Error: ${error.message}`);
    // In demo / test environments where mongod is not local, log without crashing
    if (process.env.NODE_ENV === 'production') {
      process.exit(1);
    }
  }
};

module.exports = connectDB;
```

### `middleware/auth.js`
```javascript
const jwt = require('jsonwebtoken');

const auth = async (req, res, next) => {
  try {
    const token = req.header('Authorization')?.replace('Bearer ', '');

    if (!token) {
      return res.status(401).json({ 
        message: 'No token, authorization denied' 
      });
    }

    const secret = process.env.JWT_SECRET || 'fallback_secret_key_590014867';
    const decoded = jwt.verify(token, secret);
    req.userId = decoded.userId;
    next();
  } catch (error) {
    res.status(401).json({ 
      message: 'Token is not valid' 
    });
  }
};

module.exports = auth;
```

### `models/Todo.js`
```javascript
const mongoose = require('mongoose');

const todoSchema = new mongoose.Schema({
  user: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: true,
  },
  title: {
    type: String,
    required: [true, 'Title is required'],
    trim: true,
    maxlength: [100, 'Title cannot exceed 100 characters'],
  },
  description: {
    type: String,
    trim: true,
    maxlength: [500, 'Description cannot exceed 500 characters'],
  },
  completed: {
    type: Boolean,
    default: false,
  },
  priority: {
    type: String,
    enum: ['low', 'medium', 'high'],
    default: 'medium',
  },
  dueDate: {
    type: Date,
  },
}, {
  timestamps: true,
});

module.exports = mongoose.model('Todo', todoSchema);
```

### `models/User.js`
```javascript
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');

const userSchema = new mongoose.Schema({
  username: {
    type: String,
    required: [true, 'Username is required'],
    unique: true,
    trim: true,
    minlength: [3, 'Username must be at least 3 characters'],
  },
  email: {
    type: String,
    required: [true, 'Email is required'],
    unique: true,
    lowercase: true,
    match: [/^\S+@\S+\.\S+$/, 'Please enter a valid email'],
  },
  password: {
    type: String,
    required: [true, 'Password is required'],
    minlength: [6, 'Password must be at least 6 characters'],
  },
}, {
  timestamps: true,
});

// Hash password before saving
userSchema.pre('save', async function(next) {
  if (!this.isModified('password')) return next();
  
  const salt = await bcrypt.genSalt(10);
  this.password = await bcrypt.hash(this.password, salt);
  next();
});

// Compare password helper method
userSchema.methods.comparePassword = async function(candidatePassword) {
  return await bcrypt.compare(candidatePassword, this.password);
};

module.exports = mongoose.model('User', userSchema);
```

### `routes/auth.js`
```javascript
const express = require('express');
const jwt = require('jsonwebtoken');
const User = require('../models/User');

const router = express.Router();

// @route   POST /api/auth/register
// @desc    Register a new user
router.post('/register', async (req, res) => {
  try {
    const { username, email, password } = req.body;

    if (!username || !email || !password) {
      return res.status(400).json({ message: 'Please provide username, email and password' });
    }

    const existingUser = await User.findOne({ 
      $or: [{ email }, { username }] 
    });

    if (existingUser) {
      return res.status(400).json({ 
        message: 'User with this email or username already exists' 
      });
    }

    const user = new User({ username, email, password });
    await user.save();

    const secret = process.env.JWT_SECRET || 'fallback_secret_key_590014867';
    const token = jwt.sign(
      { userId: user._id },
      secret,
      { expiresIn: '7d' }
    );

    res.status(201).json({
      message: 'User registered successfully',
      token,
      user: {
        id: user._id,
        username: user.username,
        email: user.email,
      },
    });
  } catch (error) {
    res.status(500).json({ message: 'Server error', error: error.message });
  }
});

// @route   POST /api/auth/login
// @desc    Login user & get JWT token
router.post('/login', async (req, res) => {
  try {
    const { email, password } = req.body;

    if (!email || !password) {
      return res.status(400).json({ message: 'Please provide email and password' });
    }

    const user = await User.findOne({ email });
    if (!user) {
      return res.status(401).json({ message: 'Invalid credentials' });
    }

    const isMatch = await user.comparePassword(password);
    if (!isMatch) {
      return res.status(401).json({ message: 'Invalid credentials' });
    }

    const secret = process.env.JWT_SECRET || 'fallback_secret_key_590014867';
    const token = jwt.sign(
      { userId: user._id },
      secret,
      { expiresIn: '7d' }
    );

    res.json({
      message: 'Login successful',
      token,
      user: {
        id: user._id,
        username: user.username,
        email: user.email,
      },
    });
  } catch (error) {
    res.status(500).json({ message: 'Server error', error: error.message });
  }
});

module.exports = router;
```

### `routes/todos.js`
```javascript
const express = require('express');
const Todo = require('../models/Todo');
const auth = require('../middleware/auth');

const router = express.Router();

// @route   GET /api/todos
// @desc    Get all todos for the logged-in user
router.get('/', auth, async (req, res) => {
  try {
    const todos = await Todo.find({ user: req.userId }).sort({ createdAt: -1 });
    res.json({
      count: todos.length,
      todos,
    });
  } catch (error) {
    res.status(500).json({ message: 'Server error', error: error.message });
  }
});

// @route   GET /api/todos/:id
// @desc    Get single todo by ID
router.get('/:id', auth, async (req, res) => {
  try {
    const todo = await Todo.findOne({ _id: req.params.id, user: req.userId });
    if (!todo) {
      return res.status(404).json({ message: 'Todo not found' });
    }
    res.json(todo);
  } catch (error) {
    res.status(500).json({ message: 'Server error', error: error.message });
  }
});

// @route   POST /api/todos
// @desc    Create a new todo
router.post('/', auth, async (req, res) => {
  try {
    const { title, description, priority, dueDate } = req.body;
    if (!title) {
      return res.status(400).json({ message: 'Title is required' });
    }

    const todo = new Todo({
      user: req.userId,
      title,
      description,
      priority,
      dueDate,
    });

    await todo.save();
    res.status(201).json({
      message: 'Todo created successfully',
      todo,
    });
  } catch (error) {
    res.status(500).json({ message: 'Server error', error: error.message });
  }
});

// @route   PUT /api/todos/:id
// @desc    Update a todo
router.put('/:id', auth, async (req, res) => {
  try {
    const { title, description, completed, priority, dueDate } = req.body;

    let todo = await Todo.findOne({ _id: req.params.id, user: req.userId });
    if (!todo) {
      return res.status(404).json({ message: 'Todo not found' });
    }

    if (title !== undefined) todo.title = title;
    if (description !== undefined) todo.description = description;
    if (completed !== undefined) todo.completed = completed;
    if (priority !== undefined) todo.priority = priority;
    if (dueDate !== undefined) todo.dueDate = dueDate;

    await todo.save();
    res.json({ message: 'Todo updated successfully', todo });
  } catch (error) {
    res.status(500).json({ message: 'Server error', error: error.message });
  }
});

// @route   DELETE /api/todos/:id
// @desc    Delete a todo
router.delete('/:id', auth, async (req, res) => {
  try {
    const todo = await Todo.findOneAndDelete({ _id: req.params.id, user: req.userId });
    if (!todo) {
      return res.status(404).json({ message: 'Todo not found' });
    }
    res.json({ message: 'Todo removed successfully' });
  } catch (error) {
    res.status(500).json({ message: 'Server error', error: error.message });
  }
});

module.exports = router;
```
