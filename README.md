🔐 Secure Login System

📌 Project Overview

The Secure Login System is a Python-based authentication application designed to protect user accounts through secure registration and login functionality.

The system allows users to create accounts, log in using their credentials, and access protected features. It focuses on improving account security through password hashing, input validation, and authentication checks.

🎯 Objectives

- Implement secure user registration.
- Authenticate users using their username and password.
- Protect passwords using hashing techniques.
- Prevent unauthorized access.
- Validate user inputs.
- Provide error messages for invalid login attempts.

🛠️ Technologies Used

- Programming Language: Python
- Database: SQLite
- Libraries:
  - "sqlite3"
  - "hashlib" or "bcrypt"
  - "getpass"

✨ Features

1. User Registration: Allows new users to create accounts.
2. Secure Password Storage: Stores hashed passwords instead of plain-text passwords.
3. User Login: Verifies user credentials.
4. Input Validation: Checks username and password inputs.
5. Authentication: Prevents unauthorized users from accessing protected resources.
6. Logout: Allows authenticated users to exit their sessions.

📂 Project Structure

Secure-Login-System/
│
├── main.py
├── database.py
├── auth.py
├── requirements.txt
├── users.db
└── README.md

⚙️ Installation and Setup

Step 1: Clone the Repository

git clone https://github.com/your-username/Secure-Login-System.git

Step 2: Navigate to the Project Folder

cd Secure-Login-System

Step 3: Install Dependencies

pip install -r requirements.txt

Step 4: Run the Application

python main.py

🔄 How It Works

1. The user opens the application.
2. The user selects Register or Login.
3. During registration, the password is securely hashed.
4. The username and hashed password are stored in the database.
5. During login, the entered password is verified against the stored password hash.
6. If authentication succeeds, access is granted.
7. Otherwise, an error message is displayed.

🔒 Security Measures

- Password hashing instead of plain-text storage.
- Input validation to prevent invalid data.
- Parameterized SQL queries to reduce SQL injection risks.
- Secure authentication checks.
- No storage of original passwords.

🧪 Testing

The following test cases can be used:

Test Case| Expected Result
Register a new user| Registration successful
Login with correct credentials| Login successful
Login with incorrect password| Access denied
Login with unknown username| User not found
Register an existing username| Registration rejected
Enter empty credentials| Validation error

🚀 Future Improvements

- Two-factor authentication (2FA).
- Password strength checking.
- Account lockout after repeated failed attempts.
- Password reset functionality.
- Email verification.
- Web-based login interface.

👨‍💻 Author

Your Name

📜 License

This project is developed for educational and internship purposes.
