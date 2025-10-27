// server.js
const express = require("express");
const jwt = require("jsonwebtoken");
const bodyParser = require("body-parser");

const app = express();
app.use(bodyParser.json());

// Hardcoded user (for demo purposes)
const user = {
  username: "admin",
  password: "12345",
};

// Secret key for signing JWT
const SECRET_KEY = "mySecretKey123";

// --- 1️⃣ Login Route ---
app.post("/login", (req, res) => {
  const { username, password } = req.body;

  // Check if credentials match
  if (username === user.username && password === user.password) {
    // Create a token
    const token = jwt.sign({ username }, SECRET_KEY, { expiresIn: "1h" });
    return res.json({ message: "Login successful", token });
  } else {
    return res.status(401).json({ message: "Invalid credentials" });
  }
});

// --- 2️⃣ Middleware for Token Verification ---
function verifyToken(req, res, next) {
  const authHeader = req.headers["authorization"];

  // Authorization: Bearer <token>
  const token = authHeader && authHeader.split(" ")[1];
  if (!token) {
    return res.status(403).json({ message: "Access denied. No token provided." });
  }

  try {
    const decoded = jwt.verify(token, SECRET_KEY);
    req.user = decoded; // attach user info to request
    next();
  } catch (err) {
    res.status(401).json({ message: "Invalid or expired token" });
  }
}

// --- 3️⃣ Protected Route ---
app.get("/protected", verifyToken, (req, res) => {
  res.json({
    message: "Welcome to the protected route!",
    user: req.user,
  });
});

// --- Start Server ---
const PORT = 5000;
app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
