# Lecture 15: Data Modeling, MongoDB ORM & Validation

**Course:** Backend Development (CSFS3008) — Theory Unit 2  
**Author:** Ansh Tyagi  
**SAP ID:** 590014867  

---

## 1. Objective
Implement NoSQL schema design patterns and strict data validation in **Mongoose**:
1. **Task 1**: Embedding vs Referencing trade-offs.
2. **Task 2**: E-Commerce hybrid schema modeling.
3. **Task 3**: Blog system with timestamps, virtual properties, and embedded comments.
4. **Task 4**: Custom validators, regex constraints, numeric bounds, and enums.

---

## 💻 Source Code

### `Task1_Data_Modeling/embedding_vs_referencing.js`
```javascript
// Task 1: Embedding vs Referencing in MongoDB

// Approach A: Embedded Document (1-to-Few relationship)
// Best when subdocuments are always accessed together with the parent
const userWithEmbeddedAddresses = {
    _id: "u101",
    name: "Ansh Tyagi",
    email: "tyagiansh534@gmail.com",
    addresses: [
        { type: "home", street: "Rajpur Road", city: "Dehradun", pincode: "248001" },
        { type: "work", street: "Knowledge Park", city: "Dehradun", pincode: "248007" }
    ]
};

// Approach B: Referenced Document (1-to-Many or Many-to-Many)
// Best when child documents grow indefinitely or need independent querying
const authorRef = { _id: "a1", name: "Robert C. Martin" };
const bookRef = { _id: "b1", title: "Clean Code", author_id: "a1" };
```

### `Task2_Ecommerce_Model/ecommerce_schema.js`
```javascript
// Task 2: E-Commerce Data Model (Hybrid Pattern)

const categorySchema = {
    _id: "cat_laptops",
    name: "Laptops & Notebooks",
    slug: "laptops"
};

const productDocument = {
    _id: "prod_macbook16",
    title: "MacBook Pro 16",
    price: 249999.00,
    category_id: "cat_laptops", // Referenced relationship
    specs: { // Embedded key-value specs
        cpu: "Apple M3 Max",
        ram_gb: 36,
        storage_gb: 1000
    },
    reviews: [ // Embedded recent reviews
        { user: "Aarav", rating: 5, comment: "Incredible performance!", date: new Date() }
    ],
    review_count: 1,
    average_rating: 5.0
};
```

### `Task3_Mongoose_Blog/blog_model.js`
```javascript
const mongoose = require('mongoose');

// Task 3: Mongoose Blog Schema with validations and virtuals
const commentSchema = new mongoose.Schema({
    author: { type: String, required: true },
    content: { type: String, required: true },
    createdAt: { type: Date, default: Date.now }
});

const postSchema = new mongoose.Schema({
    title: {
        type: String,
        required: [true, 'Post title is mandatory'],
        trim: true,
        minlength: [5, 'Title must be at least 5 characters long']
    },
    slug: { type: String, lowercase: true, unique: true },
    content: { type: String, required: true },
    author: { type: String, default: 'Ansh Tyagi' },
    tags: [{ type: String }],
    comments: [commentSchema], // Embedded subdocument array
    published: { type: Boolean, default: false }
}, {
    timestamps: true
});

// Virtual for comment count
postSchema.virtual('commentCount').get(function () {
    return this.comments.length;
});

const Post = mongoose.model('Post', postSchema);
module.exports = Post;
```

### `Task4_Data_Validation/validation_demo.js`
```javascript
const mongoose = require('mongoose');

// Task 4: Comprehensive Data Validation
const userSchema = new mongoose.Schema({
    username: {
        type: String,
        required: [true, 'Username is required'],
        unique: true,
        match: [/^[a-zA-Z0-9_]+$/, 'Username can only contain alphanumeric characters and underscores']
    },
    email: {
        type: String,
        required: [true, 'Email is required'],
        match: [/^\S+@\S+\.\S+$/, 'Please enter a valid email address']
    },
    age: {
        type: Number,
        min: [18, 'Must be at least 18 years old'],
        max: [100, 'Exceeds maximum allowable age']
    },
    role: {
        type: String,
        enum: {
            values: ['student', 'instructor', 'admin'],
            message: '{VALUE} is not a valid user role'
        },
        default: 'student'
    }
});

const User = mongoose.model('ValidatedUser', userSchema);
module.exports = User;
```
