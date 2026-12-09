# CodeQuest — AI-Powered Learning Platform

CodeQuest is a Flask and MySQL learning platform concept that combines programming lessons, quizzes, progress tracking, a browser-based compiler, and an Ollama-powered programming tutor.

## Features documented by the project

- Programming lessons and quiz workflows.
- Learning progress, XP, and streak tracking.
- AI tutor integration using Ollama / Llama 3.2.
- Browser-based code execution for supported languages.
- User registration and login are described as project features.

> **Authentication implementation status:** The repository README and database schema describe registration, login, and session management. The inspected application entry point imports an authentication blueprint at `routes.auth`, but the route implementation itself was not available for verification during this audit. Therefore, password hashing, password verification, session creation, logout behavior, authorization checks, and cookie flags are **not confirmed** by this documentation.

## Architecture

```text
Browser (HTML / CSS / JavaScript)
            |
            v
       Flask application
            |
     +------+-------+-----------+
     |              |           |
     v              v           v
 Authentication  Lessons     Chat / Compiler /
 blueprint       & Progress  Admin blueprints
     |              |           |
     +--------------+-----------+
                    |
                    v
                 MySQL
                    |
                    v
             Ollama / Llama 3.2
```

## Authentication: what is known

The inspected schema defines a `users` table with:
- `id`: primary key.
- `username` and `email`: unique identifiers.
- `password_hash`: a column intended to store a password hash.
- `created_at`: account creation timestamp.

A column named `password_hash` does **not** prove that the application hashes passwords correctly. The registration and login route code must be inspected to establish the algorithm, salt handling, verification behavior, and session lifecycle.

### Expected secure request lifecycle

The following is the recommended design, not a claim about the currently verified implementation:

1. Registration accepts username, email, and password over HTTPS.
2. The server validates input and hashes the password with a password-hashing algorithm such as Argon2id or scrypt.
3. Only the resulting password hash is stored in MySQL.
4. Login retrieves the stored hash and verifies the submitted password using the password-hashing library's verification function.
5. On success, the server creates a fresh authenticated session and sends a session cookie with `HttpOnly`, `Secure`, and an appropriate `SameSite` policy.
6. Protected endpoints validate the session on every request and enforce role/ownership checks.
7. Logout invalidates the server-side session and expires the cookie.

Passwords should never be stored or logged in plaintext. A password hash is not an access token; a session cookie is a browser-held credential used to refer to an authenticated session. This project should not be described as JWT-based unless the source actually issues and verifies JWTs.

## Configuration and deployment warnings

The inspected configuration currently contains development fallbacks:
- A predictable fallback Flask `SECRET_KEY`.
- A default MySQL password of `root`.
- `SESSION_TYPE = 'filesystem'` without the Flask-Session dependency in the inspected requirements file. This setting alone does not activate server-side filesystem sessions; Flask's default session mechanism is a signed client-side cookie.
- The application entry point enables Flask debug mode when run directly.
- `CORS(app)` applies a broad default CORS policy.

Before deployment:
- Require a strong `SECRET_KEY` from environment configuration; fail startup if it is missing in production.
- Use dedicated database credentials with least privilege.
- Configure CORS for the exact frontend origin.
- Set secure cookie attributes and HTTPS.
- Add CSRF protection when using cookie-based authentication.
- Confirm session rotation on login and invalidation on logout.
- Protect every user-specific endpoint, not only the login page.
- Disable debug mode and use a production WSGI server.
- Keep secrets out of Git history; rotate any credential that was ever committed.

## Technology

- Python and Flask
- MySQL
- HTML, CSS, JavaScript
- Ollama / Llama 3.2
- REST-style API blueprints

## Run locally

Install the dependencies listed in `requirements.txt`, configure MySQL and Ollama, initialize the database using the project's schema, then run:

```bash
python app.py
```

The current direct-run entry point starts Flask on port 5000 in debug mode; that is for local development only, not production deployment.

## Author

Vishalakshi Amale
