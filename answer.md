1. Security Vulnerability

The code is vulnerable to SQL Injection because it directly inserts user-controlled input (username) into the SQL query using an f-string.

query = f"SELECT * FROM users WHERE username = '{username}'"

An attacker can manipulate the SQL statement by providing specially crafted input, causing unintended database operations.

2. Exploitation Example

Suppose an attacker enters:

' OR '1'='1

The resulting query becomes:

SELECT * FROM users WHERE username = '' OR '1'='1'

Since '1'='1' is always true, the query returns all users in the database.

In databases that allow multiple statements, an attacker might attempt destructive payloads such as:

'; DROP TABLE users; --

which could modify or delete data if not properly protected.

3. Secure Rewrite

Use parameterized queries (prepared statements) so user input is treated as data rather than executable SQL.

import sqlite3

def get_user(username):
    conn = sqlite3.connect("users.db")

    try:
        cursor = conn.cursor()

        query = "SELECT * FROM users WHERE username = ?"
        cursor.execute(query, (username,))

        return cursor.fetchall()

    finally:
        conn.close()

This prevents SQL injection because the database driver safely escapes and handles the input.

4. Additional Security Improvements
A. Input Validation

Validate the username before querying:

import re

if not re.match(r"^[a-zA-Z0-9_]{3,30}$", username):
    raise ValueError("Invalid username")

Benefits:

Reduces attack surface.
Prevents malformed or unexpected input.
B. Proper Error Handling and Logging

Avoid exposing database errors to users.

try:
    cursor.execute(query, (username,))
except sqlite3.Error:
    # Log internally
    return []
