# Question 1: Context-Aware Code Generation

Write a prompt to generate a secure Python login validation function that:

1. Validates email and password inputs.
2. Uses bcrypt for password hashing.
3. Implements rate limiting to prevent brute-force attacks.
4. Handles invalid inputs and exceptions.
5. Follows PEP 8 coding standards.
6. Includes proper documentation and error messages.

## Prompt

```text
Create a beginner-friendly Python login validation program that:
1. Show a menu: 1. Register, 2. Login, 3. Quit.
2. Validate the email format using regex and reject empty or invalid inputs.
3. Show the password while the user types it, using input().
4. Require at least 8 characters and no more than 72 bytes. If the password is invalid during registration, explain why and ask for it again.
5. Hash passwords with bcrypt using 12 salt rounds and verify them with bcrypt.checkpw().
6. Save accounts (email and hashed password only) in a JSON file, so they remain after the program is closed.
7. Lock an account after 5 failed login attempts. Reset the count after a successful login or a new registration.
8. If the email is not registered, tell the user to choose 1 to register first.
9. Use try-except blocks and give a clear message for each error.
10. Follow PEP 8 and include docstrings and simple comments.
```

## Output

```python
"""A beginner-friendly login validation program.

Features:
    \* Email format validation with a regular expression.
    \* Password hashing and checking with bcrypt.
    \* Lockout after 5 failed login attempts for the same email.

Accounts (email and hashed password) are saved in users.json, next to
this file. Failed attempt counts reset when the program closes.

Install the dependency with:  pip install bcrypt
"""

import json
import re
from pathlib import Path

import bcrypt

SALT\_ROUNDS = 12
MAX\_FAILED\_ATTEMPTS = 5
MIN\_PASSWORD\_LENGTH = 8
MAX\_PASSWORD\_BYTES = 72  # bcrypt cannot use more than 72 bytes
USERS\_FILE = Path(\_\_file\_\_).with\_name("users.json")

# Something like name@example.com (letters, digits and . \_ % + - allowed)
EMAIL\_PATTERN = re.compile(
    r"\[A-Za-z0-9.\_%+-]+@(?:\[A-Za-z0-9-]+\\.)+\[A-Za-z]{2,}"
)


class LoginError(Exception):
    """Base class for all errors raised by this program."""


class InvalidInputError(LoginError):
    """Raised when the email or password is empty or badly formed."""


class InvalidPasswordError(InvalidInputError):
    """Raised when a password breaks the password rules."""


class UnregisteredEmailError(LoginError):
    """Raised when no account exists for the email."""


class IncorrectPasswordError(LoginError):
    """Raised when the password does not match the account."""


class AccountLockedError(LoginError):
    """Raised when an email has too many failed login attempts."""


def validate\_email(email):
    """Check an email address and return it in a standard form.

    Args:
        email (str): The email typed by the user.

    Returns:
        str: The email without surrounding spaces, in lowercase.

    Raises:
        InvalidInputError: If the email is empty or badly formatted.
    """
    email = email.strip().lower()
    if not email:
        raise InvalidInputError("Email cannot be empty.")
    if not EMAIL\_PATTERN.fullmatch(email):
        raise InvalidInputError(
            "Invalid email format. Example: name@example.com"
        )
    return email


def validate\_password(password):
    """Check that a password is not empty and not too long for bcrypt.

    Args:
        password (str): The password typed by the user.

    Raises:
        InvalidPasswordError: If the password is empty, blank or too long.
    """
    if not password.strip():
        raise InvalidPasswordError("Password cannot be empty.")
    if len(password.encode("utf-8")) > MAX\_PASSWORD\_BYTES:
        raise InvalidPasswordError(
            f"Password is too long (maximum {MAX\_PASSWORD\_BYTES} bytes)."
        )


class LoginSystem:
    """Store user accounts and handle registration and login."""

    def \_\_init\_\_(self, users\_file=USERS\_FILE):
        """Load saved users and start with no failed attempts."""
        self.\_users\_file = users\_file
        self.\_users = self.\_load\_users()  # email -> hashed password
        self.\_failed\_attempts = {}  # email -> number of failures

    def \_load\_users(self):
        """Read the saved accounts, or return none on the first run."""
        try:
            with open(self.\_users\_file, encoding="utf-8") as file:
                return json.load(file)
        except FileNotFoundError:
            return {}

    def \_save\_users(self):
        """Write all accounts to the JSON file."""
        with open(self.\_users\_file, "w", encoding="utf-8") as file:
            json.dump(self.\_users, file, indent=4)

    def register(self, email, password):
        """Create a new account.

        Args:
            email (str): The new user's email.
            password (str): The new user's password.

        Raises:
            InvalidInputError: If the input is invalid or the email
                is already registered.
        """
        email = validate\_email(email)
        validate\_password(password)

        if len(password) < MIN\_PASSWORD\_LENGTH:
            raise InvalidPasswordError(
                "Password must be at least "
                f"{MIN\_PASSWORD\_LENGTH} characters long."
            )
        if email in self.\_users:
            raise InvalidInputError("This email is already registered.")

        salt = bcrypt.gensalt(rounds=SALT\_ROUNDS)
        hashed = bcrypt.hashpw(password.encode("utf-8"), salt)
        # JSON stores text, so turn the hash bytes into a string.
        self.\_users\[email] = hashed.decode("utf-8")
        try:
            self.\_save\_users()
        except OSError:
            del self.\_users\[email]
            raise
        self.\_failed\_attempts.pop(email, None)

    def login(self, email, password):
        """Log a user in.

        Args:
            email (str): The user's email.
            password (str): The user's password.

        Returns:
            str: The email of the logged-in user.

        Raises:
            InvalidInputError: If the input is empty or badly formatted.
            AccountLockedError: If there were too many failed attempts.
            UnregisteredEmailError: If the email has no account.
            IncorrectPasswordError: If the password is wrong.
        """
        email = validate\_email(email)
        validate\_password(password)

        # Check the lock first, so a locked account rejects
        # even the correct password.
        if self.\_failed\_attempts.get(email, 0) >= MAX\_FAILED\_ATTEMPTS:
            raise AccountLockedError(
                "Too many failed attempts. This account is locked."
            )

        try:
            stored\_hash = self.\_users\[email]
        except KeyError:
            remaining = self.\_record\_failure(email)
            raise UnregisteredEmailError(
                "Email not registered. Choose 1 to register first. "
                f"Attempts remaining: {remaining}"
            ) from None

        if not bcrypt.checkpw(
            password.encode("utf-8"), stored\_hash.encode("utf-8")
        ):
            remaining = self.\_record\_failure(email)
            raise IncorrectPasswordError(
                f"Incorrect password. Attempts remaining: {remaining}"
            )

        # A successful login resets the counter.
        self.\_failed\_attempts.pop(email, None)
        return email

    def \_record\_failure(self, email):
        """Count one failed login and return the attempts remaining."""
        failures = self.\_failed\_attempts.get(email, 0) + 1
        self.\_failed\_attempts\[email] = failures
        return MAX\_FAILED\_ATTEMPTS - failures


def register\_user(system, email):
    """Ask for a password until it is valid, then create the account."""
    while True:
        password = input("Enter password (min 8 characters): ")
        try:
            system.register(email, password)
            print("Registration successful. You can now log in.")
            return
        except InvalidPasswordError as error:
            print(f"Error: {error} Please try again.")


def main():
    """Show a menu until the user chooses to quit."""
    try:
        system = LoginSystem()
    except (OSError, ValueError):
        print(f"Error: Could not read {USERS\_FILE}. Check or delete it.")
        return

    while True:
        print("\\n1. Register\\n2. Login\\n3. Quit")

        try:
            choice = input("Choose an option (1-3): ").strip()

            if choice == "3":
                break
            if choice not in ("1", "2"):
                print("Please enter 1, 2 or 3.")
                continue

            # Check the email before asking for the password.
            email = validate\_email(input("Email: "))

            if choice == "1":
                register\_user(system, email)
            else:
                password = input("Enter password: ")
                user = system.login(email, password)
                print(f"Login successful. Welcome, {user}!")

        except LoginError as error:
            print(f"Error: {error}")
        except OSError:
            print("Error: Could not save the account. Please try again.")
        except (KeyboardInterrupt, EOFError):
            print()
            break

    print("Goodbye!")


if \_\_name\_\_ == "\_\_main\_\_":
    main()
```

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

