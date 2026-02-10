# Task 14: Database Operations Using SQLite

## 📌 Overview
This task demonstrates how to perform **basic database operations** in Python using **SQLite**.  
It covers creating a database, defining tables, inserting, reading, updating, and deleting records using **secure parameterized queries**.

This simulates real-world backend data storage for small to medium applications.

---

## 🛠 Tools Used
- Python  
- Built-in `sqlite3` module  
- VS Code  
- DB Browser for SQLite (optional for visualization)

---

## 📂 Project Files
- `database_app.py` – Python script for database operations  
- `users.db` – SQLite database file (auto-generated)

---

## 🔑 Key Concepts Covered
- Connecting to SQLite database  
- Creating tables programmatically  
- Inserting records dynamically  
- Fetching records using `SELECT` queries  
- Updating and deleting records  
- Parameterized queries (SQL injection prevention)  
- Committing transactions  
- Closing database connections properly  
- Displaying query results neatly  

---

## ▶ How to Run
```bash
python database_app.py
After running, a file named users.db will be created automatically.

🧾 Source Code (database_app.py)
# TASK 14: Database Operations Using SQLite
# This script demonstrates basic CRUD operations using sqlite3

import sqlite3

# -----------------------------
# 1. Connect to SQLite database
# -----------------------------
connection = sqlite3.connect("users.db")
cursor = connection.cursor()

# -----------------------------
# 2. Create table
# -----------------------------
cursor.execute("""
CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    email TEXT NOT NULL,
    age INTEGER
)
""")

print("Table created successfully.")

# -----------------------------
# 3. Insert user records
# -----------------------------
users = [
    ("Dhruvil", "dhruvil@gmail.com", 21),
    ("Amit", "amit@gmail.com", 22),
    ("Neha", "neha@gmail.com", 20)
]

cursor.executemany(
    "INSERT INTO users (name, email, age) VALUES (?, ?, ?)",
    users
)

connection.commit()
print("Records inserted successfully.")

# -----------------------------
# 4. Fetch records
# -----------------------------
cursor.execute("SELECT * FROM users")
records = cursor.fetchall()

print("\n--- User Records ---")
for row in records:
    print(row)

# -----------------------------
# 5. Update a record
# -----------------------------
cursor.execute(
    "UPDATE users SET age = ? WHERE name = ?",
    (23, "Amit")
)
connection.commit()
print("\nRecord updated successfully.")

# -----------------------------
# 6. Delete a record
# -----------------------------
cursor.execute(
    "DELETE FROM users WHERE name = ?",
    ("Neha",)
)
connection.commit()
print("Record deleted successfully.")

# -----------------------------
# 7. Fetch records after update & delete
# -----------------------------
cursor.execute("SELECT * FROM users")
updated_records = cursor.fetchall()

print("\n--- Updated User Records ---")
for row in updated_records:
    print(row)

# -----------------------------
# 8. Close connection
# -----------------------------
connection.close()
print("\nDatabase connection closed.")
