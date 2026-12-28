# Question 1: Context-Aware Code Generation

Write a prompt to generate a secure Python login validation function that:

1. Validates email and password inputs.
2. Uses bcrypt for password hashing.
3. Implements rate limiting to prevent brute-force attacks.
4. Handles invalid inputs and exceptions.
5. Follows PEP 8 coding standards.
6. Includes proper documentation and error messages.

## Prompt

Create a beginner-friendly Python login authentication program using SQLite and bcrypt with these requirements:
1. Validate email using regular expressions.
2. Validate passwords (minimum 8 characters, non-empty and maximum 72 UTF-8 bytes).
3. Hash passwords using bcrypt with 12 salt rounds and verify using bcrypt.checkpw().
4. Store user emails and hashed passwords in an SQLite database named users.db.
5. Create a users table with id, email (unique) and password columns.
6. Implement user registration and login using parameterized SQL queries.
7. Allow a maximum of 5 failed login attempts per email and reset attempts after successful login or program restart.
8. Handle duplicate emails, invalid inputs, unregistered emails and incorrect passwords.
9. Use a LoginSystem class with separate validation, registration, login and failure-tracking methods.
10. Provide a menu: Register, Login and Quit.
Generate complete, executable Python code using only sqlite3, re and bcrypt. Keep the code simple, beginner-friendly and follow the requirements without adding extra features.

## Output


import sqlite3
import re
import bcrypt


class LoginSystem:

    def __init__(self):
        self.conn = sqlite3.connect("users.db")
        self.cursor = self.conn.cursor()
        self.attempts = {}

        self.cursor.execute("""
            CREATE TABLE IF NOT EXISTS users (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                email TEXT UNIQUE,
                password BLOB
            )
        """)
        self.conn.commit()

    def validate_email(self, email):
        return re.fullmatch(
            r"[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}",
            email
        ) is not None

    def validate_password(self, password):
        return (
            password != "" and
            len(password) >= 8 and
            len(password.encode("utf-8")) <= 72
        )

    def register(self):
        email = input("Enter email: ")
        password = input("Enter password: ")

        if not self.validate_email(email):
            print("Invalid email!")
            return

        if not self.validate_password(password):
            print("Invalid password!")
            return

        hashed = bcrypt.hashpw(
            password.encode("utf-8"),
            bcrypt.gensalt(rounds=12)
        )

        try:
            self.cursor.execute(
                "INSERT INTO users (email, password) VALUES (?, ?)",
                (email, hashed)
            )
            self.conn.commit()
            print("Registration successful!")

        except sqlite3.IntegrityError:
            print("Email already registered!")

    def track_failure(self, email):
        self.attempts[email] = self.attempts.get(email, 0) + 1

        if self.attempts[email] >= 5:
            print("Maximum login attempts reached!")
        else:
            print("Incorrect password!")
            print("Attempts remaining:", 5 - self.attempts[email])

    def login(self):
        email = input("Enter email: ")
        password = input("Enter password: ")

        if not self.validate_email(email):
            print("Invalid email!")
            return

        if not self.validate_password(password):
            print("Invalid password!")
            return

        if self.attempts.get(email, 0) >= 5:
            print("Account temporarily blocked!")
            return

        self.cursor.execute(
            "SELECT password FROM users WHERE email = ?",
            (email,)
        )
        user = self.cursor.fetchone()

        if user is None:
            print("Email not registered!")
            return

        if bcrypt.checkpw(password.encode("utf-8"), user[0]):
            self.attempts[email] = 0
            print("Login successful!")
        else:
            self.track_failure(email)

    def close(self):
        self.conn.close()


system = LoginSystem()

while True:
    print("\n1. Register")
    print("2. Login")
    print("3. Quit")

    choice = input("Enter choice: ")

    if choice == "1":
        system.register()

    elif choice == "2":
        system.login()

    elif choice == "3":
        system.close()
        print("Program ended.")
        break

    else:
        print("Invalid choice!")


## Function Output

```text
1. Register
2. Login
3. Quit
Choose an option (1-3): 1
Email: sunaina123@gmail.com
Enter password (min 8 characters): sana7498
Registration successful. You can now log in.

1. Register
2. Login
3. Quit
Choose an option (1-3): 2
Email: sunaina123@gmail.com
Enter password: sana7498
Login successful. Welcome, sunaina123@gmail.com!

1. Register
2. Login
3. Quit
Choose an option (1-3): 3
Goodbye!
```

