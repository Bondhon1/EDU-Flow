# EDU Flow

> A lightweight PHP-based school/course management system for faculty and students.

## Overview

EDU Flow is a simple web application implemented in PHP intended for managing courses, assignments, quizzes, messaging, and basic notifications. The project separates faculty and student functionality and uses a MySQL database for storage.

## Features

- User registration and authentication
- Faculty: create/manage courses, assignments, quizzes, submit grades, send messages
- Student: enroll in courses, submit assignments, take quizzes, view grades, messaging
- File uploads for assignments and course materials
- Basic notification system (cron-based)

## Prerequisites

- PHP 7.4 or newer
- MySQL / MariaDB
- Web server (Apache, Nginx, or IIS)
- Optional: phpMyAdmin for database import

## Quick Setup

1. Place the project directory under your web server document root (e.g., `www` or `htdocs`).
2. Create a MySQL database and import the schema from `school.sql`:

```bash
mysql -u your_user -p your_database < school.sql
```

3. Configure database connection in `DBConnect.php`. Update the host, username, password, and database name variables to match your environment.

4. Ensure the `uploads/` directory (and subfolders) are writable by the web server user so file uploads work correctly.

5. (Optional) Configure a virtual host in Apache/Nginx pointing to the project folder for a cleaner URL.

6. Access the site in your browser (e.g., `http://localhost/your-project-folder/`) and register a user or use any provided demo accounts.

## Project Structure

- `index.php`, `login.php`, `register.php`, `logout.php` — core entry points
- `DBConnect.php` — database connection configuration
- `auth_check.php` — authentication checks
- `faculty/` — faculty-facing pages and APIs
- `student/` — student-facing pages and APIs
- `includes/` — shared UI components and helpers (e.g., `navbar.php`, `notification_helper.php`)
- `uploads/` — user-uploaded files (assignments, materials)
- `school.sql` — database schema and initial data
- `css/`, `img/` — static assets

## Usage Notes

- To import initial data or reset the schema, re-import `school.sql` after backing up important data.
- Notification sending is handled by `notification_cron.php` — set up a scheduled task (cron job or Windows Task Scheduler) to run it periodically.

## Development

- Follow the existing coding style (simple procedural PHP + includes). Keep changes minimal and consistent.
- There are no automated tests included; add tests or linters as needed.

## Deployment

- Use HTTPS in production. Configure proper permissions for `uploads/` and other writable folders.
- Secure `DBConnect.php` and never commit production credentials.

## Contributing

Contributions are welcome. Please open issues for bug reports or feature requests and submit pull requests for fixes or enhancements.

## Known Limitations

- Minimal validation and sanitization in some places — review inputs before deploying publicly.
- No rate-limiting or advanced security features out of the box.

## License

This project does not include a license file.

## Contact

For questions or help, open an issue in the repository or contact the project maintainer.
