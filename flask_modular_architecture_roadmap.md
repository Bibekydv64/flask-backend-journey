# Flask Modular Architecture --- Complete Learning Roadmap

**Stack:** Python + Flask + MySQL Connector + HTML + CSS + JavaScript +
Pytest

**Goal:** Build a modular, maintainable Employee Management System from
beginner level to freelance-ready level.

------------------------------------------------------------------------

# 1. Complete Project Architecture

``` text
employee_management/
│
├── app.py
├── config.py
├── extensions.py
│
├── routes/
│   ├── __init__.py
│   ├── employee_routes.py
│   └── auth_routes.py
│
├── services/
│   ├── __init__.py
│   ├── employee_service.py
│   └── auth_service.py
│
├── repositories/
│   ├── __init__.py
│   └── employee_repository.py
│
├── database/
│   ├── __init__.py
│   ├── connection.py
│   └── schema.sql
│
├── templates/
│   ├── base.html
│   ├── dashboard.html
│   ├── employees.html
│   ├── add_employee.html
│   ├── edit_employee.html
│   └── login.html
│
├── static/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── script.js
│   └── images/
│
└── tests/
    ├── __init__.py
    ├── conftest.py
    ├── test_employee.py
    ├── test_employee_service.py
    └── test_employee_repository.py
```

## 2. Understand the Connection Between Folders

``` text
                   USER
                    |
                    v
               HTML TEMPLATE
                    |
                    v
               ROUTES LAYER
             (URLs and requests)
                    |
                    v
              SERVICES LAYER
             (Business logic)
                    |
                    v
            REPOSITORY LAYER
             (SQL operations)
                    |
                    v
            DATABASE CONNECTION
                    |
                    v
                 MYSQL
```

Additional connections:

``` text
app.py
  |
  |---- config.py
  |
  |---- extensions.py
  |
  |---- routes/
  |
  |---- templates/
  |
  |---- static/

tests/
  |
  |---- app.py
  |---- routes/
  |---- services/
  |---- repositories/
```

**Dependency rule:**

-   Routes call Services.
-   Services call Repositories.
-   Repositories call Database Connection.
-   Templates receive data from Routes.
-   Tests verify the behavior of these layers.

Avoid making a Repository import a Route or a Service import a Route.
That creates poor dependency direction.

------------------------------------------------------------------------

# PHASE 1 --- Flask Foundation

**Estimated time:** 4--5 days

### What you learn

-   Flask installation
-   Virtual environment
-   Flask application
-   Routes
-   GET and POST
-   Request and response
-   `render_template()`
-   `redirect()`
-   `url_for()`
-   Jinja2
-   HTML form submission

### Project: Basic Employee Management

**Architecture**

``` text
employee_management/
│
├── app.py
└── templates/
    ├── index.html
    └── employees.html
```

### Example: app.py

``` python
from flask import Flask, render_template, request, redirect, url_for

app = Flask(__name__)

employees = []

@app.route("/")
def home():
    return render_template("index.html")


@app.route("/employees")
def employee_list():
    return render_template(
        "employees.html",
        employees=employees
    )


@app.route("/add", methods=["GET", "POST"])
def add_employee():

    if request.method == "POST":

        name = request.form.get("name", "").strip()

        if not name:
            return "Employee name is required", 400

        employees.append({"name": name})

        return redirect(url_for("employee_list"))

    return """
        <form method="POST">
            <input name="name" placeholder="Employee name">
            <button type="submit">Add Employee</button>
        </form>
    """


if __name__ == "__main__":
    app.run(debug=True)
```

### Example: employees.html

``` html
<h1>Employee List</h1>

{% for employee in employees %}
    <p>{{ employee.name }}</p>
{% else %}
    <p>No employees found.</p>
{% endfor %}
```

### What you must understand

When a user visits `/employees`:

1.  Flask receives the request.
2.  Flask finds the matching route.
3.  The route prepares employee data.
4.  `render_template()` sends data to HTML.
5.  The browser displays the employee list.

**Phase project:** Basic Employee Management System using a Python list.

**Completion test:** Can you independently create a GET route, POST
route, HTML form and display submitted data?

------------------------------------------------------------------------

# PHASE 2 --- Modular Flask Architecture

**Estimated time:** 5--6 days

### What you learn

-   Python modules and packages
-   `__init__.py`
-   Importing files
-   Blueprints
-   Blueprint registration
-   Separating routes into files
-   Avoiding circular imports

### Project: Modular Employee Management

**Architecture**

``` text
employee_management/
│
├── app.py
│
├── routes/
│   ├── __init__.py
│   └── employee_routes.py
│
└── templates/
    └── employees.html
```

### Example: routes/employee_routes.py

``` python
from flask import Blueprint, render_template

employee_bp = Blueprint("employee", __name__)

employees = [
    {"id": 1, "name": "Bibek"},
    {"id": 2, "name": "Ram"}
]


@employee_bp.route("/employees")
def employee_list():

    return render_template(
        "employees.html",
        employees=employees
    )
```

### Example: routes/**init**.py

``` python
from .employee_routes import employee_bp
```

### Example: app.py

``` python
from flask import Flask
from routes import employee_bp

app = Flask(__name__)

app.register_blueprint(employee_bp)

if __name__ == "__main__":
    app.run(debug=True)
```

### Example: employees.html

``` html
<h1>Employee Management</h1>

{% for employee in employees %}
    <p>{{ employee.id }} - {{ employee.name }}</p>
{% endfor %}
```

### How the files connect

``` text
app.py
  |
  v
routes/__init__.py
  |
  v
employee_routes.py
  |
  v
employees.html
```

**Important:** A Blueprint does not create another Flask application. It
organizes routes that are registered with the main Flask application.

**Phase project:** Modular Employee Management System.

**Completion test:** Can you create a second Blueprint for departments
and register it without breaking the employee Blueprint?

------------------------------------------------------------------------

# PHASE 3 --- MySQL Connector and Database Connection

**Estimated time:** 5--6 days

### What you learn

-   MySQL database and tables
-   `mysql-connector-python`
-   Database connection
-   Cursor
-   `execute()`
-   `fetchone()` and `fetchall()`
-   `INSERT`, `SELECT`, `UPDATE`, `DELETE`
-   `commit()` and `rollback()`
-   Parameterized SQL queries
-   Closing connections safely

### Installation

``` bash
pip install flask mysql-connector-python
```

### Example: config.py

``` python
import os


class Config:

    SECRET_KEY = os.getenv("SECRET_KEY", "dev-only-change-me")

    DB_HOST = os.getenv("DB_HOST", "localhost")
    DB_USER = os.getenv("DB_USER", "root")
    DB_PASSWORD = os.getenv("DB_PASSWORD", "")
    DB_NAME = os.getenv("DB_NAME", "employee_db")
```

### Example: database/schema.sql

``` sql
CREATE DATABASE employee_db;

USE employee_db;

CREATE TABLE employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    salary DECIMAL(10, 2) NOT NULL
);
```

### Example: database/connection.py

``` python
import mysql.connector
from config import Config


def get_db_connection():

    return mysql.connector.connect(
        host=Config.DB_HOST,
        user=Config.DB_USER,
        password=Config.DB_PASSWORD,
        database=Config.DB_NAME
    )
```

### Example: Read employees directly

``` python
from database.connection import get_db_connection


def get_employees():

    connection = get_db_connection()
    cursor = None

    try:
        cursor = connection.cursor(dictionary=True)

        cursor.execute("SELECT * FROM employees")

        return cursor.fetchall()

    finally:
        if cursor:
            cursor.close()

        connection.close()
```

### Example: Insert employee

``` python
from database.connection import get_db_connection


def add_employee(name, salary):

    connection = get_db_connection()
    cursor = None

    try:
        cursor = connection.cursor()

        query = """
            INSERT INTO employees (name, salary)
            VALUES (%s, %s)
        """

        cursor.execute(query, (name, salary))

        connection.commit()

    except Exception:
        connection.rollback()
        raise

    finally:
        if cursor:
            cursor.close()

        connection.close()
```

**Security rule:** Use `%s` placeholders and pass values separately.
Never build SQL by directly joining user input into query strings.

**Phase project:** Employee CRUD using Flask and MySQL Connector.

**Completion test:** Can you independently connect Flask to MySQL and
perform all four CRUD operations?

------------------------------------------------------------------------

# PHASE 4 --- Repository Layer

**Estimated time:** 4--5 days

### What you learn

-   Repository pattern
-   Separating SQL from Routes
-   Database operations in one layer
-   Reusable database functions
-   Returning database records to Services

### Why do we need this?

Without a Repository:

``` text
Route
  |
  |---- SQL query
  |
  |---- Database connection
  |
  |---- Validation
  |
  |---- HTML response
```

This makes routes difficult to maintain.

With a Repository:

``` text
Route
  |
  v
Service
  |
  v
Repository
  |
  v
MySQL
```

### Example: repositories/employee_repository.py

``` python
from database.connection import get_db_connection


def get_all_employees():

    connection = get_db_connection()
    cursor = None

    try:
        cursor = connection.cursor(dictionary=True)

        cursor.execute("SELECT * FROM employees")

        return cursor.fetchall()

    finally:
        if cursor:
            cursor.close()

        connection.close()


def create_employee(name, salary):

    connection = get_db_connection()
    cursor = None

    try:
        cursor = connection.cursor()

        query = """
            INSERT INTO employees (name, salary)
            VALUES (%s, %s)
        """

        cursor.execute(query, (name, salary))
        connection.commit()

        return cursor.lastrowid

    except Exception:
        connection.rollback()
        raise

    finally:
        if cursor:
            cursor.close()

        connection.close()


def get_employee_by_id(employee_id):

    connection = get_db_connection()
    cursor = None

    try:
        cursor = connection.cursor(dictionary=True)

        cursor.execute(
            "SELECT * FROM employees WHERE id = %s",
            (employee_id,)
        )

        return cursor.fetchone()

    finally:
        if cursor:
            cursor.close()

        connection.close()


def delete_employee(employee_id):

    connection = get_db_connection()
    cursor = None

    try:
        cursor = connection.cursor()

        cursor.execute(
            "DELETE FROM employees WHERE id = %s",
            (employee_id,)
        )

        connection.commit()

        return cursor.rowcount > 0

    except Exception:
        connection.rollback()
        raise

    finally:
        if cursor:
            cursor.close()

        connection.close()
```

### What belongs in Repository?

  Function                 Responsibility
  ------------------------ ---------------------
  `create_employee()`      Insert employee
  `get_all_employees()`    Fetch all employees
  `get_employee_by_id()`   Fetch one employee
  `update_employee()`      Update employee
  `delete_employee()`      Delete employee
  `search_employee()`      Search employee

**Phase project:** Employee CRUD v2 using a Repository layer.

**Completion test:** Can you move all SQL queries out of your Route
files?

------------------------------------------------------------------------

# PHASE 5 --- Service Layer

**Estimated time:** 5--6 days

### What you learn

-   Business logic
-   Input validation
-   Service functions
-   Exception handling
-   Route-Service-Repository connection
-   Reusable business rules

### Example: services/employee_service.py

``` python
from repositories.employee_repository import (
    create_employee,
    get_all_employees,
    get_employee_by_id
)


def get_employees():

    return get_all_employees()


def add_employee(name, salary):

    name = (name or "").strip()

    if not name:
        raise ValueError("Employee name is required")

    if len(name) < 2:
        raise ValueError("Name must contain at least 2 characters")

    try:
        salary = float(salary)
    except (TypeError, ValueError):
        raise ValueError("Salary must be a valid number")

    if salary <= 0:
        raise ValueError("Salary must be greater than zero")

    return create_employee(name, salary)


def find_employee(employee_id):

    if employee_id <= 0:
        raise ValueError("Invalid employee ID")

    employee = get_employee_by_id(employee_id)

    if employee is None:
        raise ValueError("Employee not found")

    return employee
```

### Example: routes/employee_routes.py

``` python
from flask import (
    Blueprint,
    render_template,
    request,
    redirect,
    url_for,
    flash
)

from services.employee_service import (
    get_employees,
    add_employee
)

employee_bp = Blueprint("employee", __name__)


@employee_bp.route("/employees")
def employee_list():

    employees = get_employees()

    return render_template(
        "employees.html",
        employees=employees
    )


@employee_bp.route("/employees/add", methods=["GET", "POST"])
def add_employee_route():

    if request.method == "POST":

        name = request.form.get("name")
        salary = request.form.get("salary")

        try:
            add_employee(name, salary)
            flash("Employee added successfully", "success")

            return redirect(url_for("employee.employee_list"))

        except ValueError as error:
            flash(str(error), "error")

    return render_template("add_employee.html")
```

### How everything connects

``` text
Browser
  |
  v
employee_routes.py
  |
  | calls get_employees()
  v
employee_service.py
  |
  | calls get_all_employees()
  v
employee_repository.py
  |
  | calls get_db_connection()
  v
MySQL
```

### Remember the difference

-   Route: What happens when a URL is requested?
-   Service: What rules must be followed?
-   Repository: How do we access the data?
-   Database Connection: How do we connect to MySQL?

**Phase project:** Employee Management Pro with validation and separated
business logic.

**Completion test:** Can you explain why salary validation belongs in
the Service rather than the Repository?

------------------------------------------------------------------------

# PHASE 6 --- Authentication and Security

**Estimated time:** 5--6 days

### What you learn

-   User registration
-   Login and logout
-   Password hashing
-   Session management
-   Authentication
-   Authorization
-   Admin and employee roles
-   CSRF protection
-   Protected routes

### Installation

``` bash
pip install flask-login flask-wtf
```

### Example: extensions.py

``` python
from flask_login import LoginManager
from flask_wtf.csrf import CSRFProtect

login_manager = LoginManager()
csrf = CSRFProtect()
```

### Example: app.py

``` python
from flask import Flask
from extensions import login_manager, csrf
from routes import employee_bp


def create_app():

    app = Flask(__name__)

    app.config.from_object("config.Config")

    login_manager.init_app(app)
    csrf.init_app(app)

    app.register_blueprint(employee_bp)

    return app


if __name__ == "__main__":
    app = create_app()
    app.run(debug=True)
```

### Example: services/auth_service.py

``` python
from werkzeug.security import (
    generate_password_hash,
    check_password_hash
)


def hash_password(password):

    return generate_password_hash(password)


def verify_password(password, stored_hash):

    return check_password_hash(stored_hash, password)
```

### Example: password usage

``` python
password = "example-password"

stored_hash = hash_password(password)

if verify_password(password, stored_hash):
    print("Login successful")
else:
    print("Invalid password")
```

### Example: protected route

``` python
from flask import Blueprint
from flask_login import login_required

employee_bp = Blueprint("employee", __name__)


@employee_bp.route("/admin")
@login_required
def admin_dashboard():

    return "Welcome to Admin Dashboard"
```

This is only the foundation. A complete login system also needs a user
table, user repository, Flask-Login user loader, login route, logout
route, and role authorization.

**Phase project:** Employee Admin Portal with login, logout and
role-based access.

**Completion test:** Can you explain the difference between
authentication and authorization?

------------------------------------------------------------------------

# PHASE 7 --- Pytest and Testing

**Estimated time:** 6--7 days

### What you learn

-   Pytest installation
-   Test functions
-   Assertions
-   Fixtures
-   `conftest.py`
-   Flask test client
-   Unit testing
-   Route testing
-   Service testing
-   Repository integration testing
-   Mocking database dependencies

### Installation

``` bash
pip install pytest
```

### Example: app.py

``` python
from flask import Flask


def create_app(test_config=None):

    app = Flask(__name__)

    app.config.update(
        SECRET_KEY="test-secret",
        TESTING=True
    )

    if test_config:
        app.config.update(test_config)

    from routes.employee_routes import employee_bp

    app.register_blueprint(employee_bp)

    return app
```

### Example: tests/conftest.py

``` python
import pytest
from app import create_app


@pytest.fixture
def app():

    app = create_app({
        "TESTING": True,
        "SECRET_KEY": "test-secret"
    })

    yield app


@pytest.fixture
def client(app):

    return app.test_client()
```

### Example: tests/test_employee.py

``` python
def test_home_page(client):

    response = client.get("/")

    assert response.status_code == 200
```

### Example: tests/test_employee_service.py

``` python
import pytest

from services.employee_service import add_employee


def test_empty_employee_name():

    with pytest.raises(ValueError):
        add_employee("", 50000)


def test_invalid_salary():

    with pytest.raises(ValueError):
        add_employee("Bibek", "invalid")
```

**Important:** The service examples above call the Repository, so these
tests must mock the database-writing function or use a dedicated test
database. Do not run tests against your real production database.

### Run tests

``` bash
pytest
```

**Phase project:** Tested Employee Management System.

**Completion test:** Can you write a test for an invalid employee name
without connecting to MySQL?

------------------------------------------------------------------------

# PHASE 8 --- Freelance-Ready Flask Architecture

**Estimated time:** 7--10 days

### What you learn

-   Application factory
-   Environment variables
-   Production configuration
-   Database connection management
-   Logging
-   Error handlers
-   Pagination
-   Search and filtering
-   Database indexes
-   REST API basics
-   Deployment
-   Git and GitHub
-   Backups and maintenance

### Example: Application Factory

``` python
from flask import Flask
from extensions import login_manager, csrf


def create_app(test_config=None):

    app = Flask(__name__)

    app.config.from_object("config.Config")

    if test_config:
        app.config.update(test_config)

    login_manager.init_app(app)
    csrf.init_app(app)

    from routes.employee_routes import employee_bp
    from routes.auth_routes import auth_bp

    app.register_blueprint(employee_bp)
    app.register_blueprint(auth_bp)

    return app
```

The `auth_routes.py` module must define and export `auth_bp` before this
version can run. If authentication is not implemented yet, register only
the employee Blueprint.

### Example: Pagination SQL

``` python
def get_employees_paginated(limit, offset):

    connection = get_db_connection()
    cursor = None

    try:
        cursor = connection.cursor(dictionary=True)

        query = """
            SELECT *
            FROM employees
            ORDER BY id DESC
            LIMIT %s OFFSET %s
        """

        cursor.execute(query, (limit, offset))

        return cursor.fetchall()

    finally:
        if cursor:
            cursor.close()

        connection.close()
```

### Example: Search SQL

``` python
def search_employee(keyword):

    connection = get_db_connection()
    cursor = None

    try:
        cursor = connection.cursor(dictionary=True)

        query = """
            SELECT *
            FROM employees
            WHERE name LIKE %s
        """

        cursor.execute(query, (f"%{keyword}%",))

        return cursor.fetchall()

    finally:
        if cursor:
            cursor.close()

        connection.close()
```

### Example: REST API Route

``` python
from flask import Blueprint, jsonify
from services.employee_service import get_employees

api_bp = Blueprint("api", __name__, url_prefix="/api")


@api_bp.route("/employees")
def employee_api():

    employees = get_employees()

    return jsonify(employees)
```

### Example: Error Handler

``` python
@app.errorhandler(404)
def page_not_found(error):

    return {"error": "Page not found"}, 404
```

### Example: Logging

``` python
import logging

logging.basicConfig(level=logging.INFO)

logger = logging.getLogger(__name__)

logger.info("Employee application started")
```

**Phase project:** Professional Employee Management System with
authentication, CRUD, search, pagination, tests and REST API.

**Completion test:** Can you explain how your application behaves when
10,000 employees exist and the user requests only page one?

------------------------------------------------------------------------

# 3. Important Architecture Responsibilities

  -----------------------------------------------------------------------
  File / Folder                       What you write there
  ----------------------------------- -----------------------------------
  `app.py`                            Create and configure Flask
                                      application

  `config.py`                         Database settings, secret key,
                                      environment configuration

  `extensions.py`                     Shared Flask extension objects

  `routes/`                           URLs, requests, responses,
                                      redirects

  `services/`                         Validation and business rules

  `repositories/`                     SQL queries and database operations

  `database/connection.py`            MySQL connection creation

  `database/schema.sql`               Database tables and schema

  `templates/`                        HTML and Jinja2

  `static/`                           CSS, JavaScript, images

  `tests/`                            Automated tests
  -----------------------------------------------------------------------

# 4. Recommended Learning Order

  Phase   Main skill                    Project
  ------- ----------------------------- ------------------------------
  1       Flask fundamentals            Basic Employee App
  2       Blueprints and modules        Modular Employee App
  3       MySQL Connector               Employee CRUD
  4       Repository pattern            Employee CRUD v2
  5       Service layer                 Employee Management Pro
  6       Authentication and security   Admin Portal
  7       Pytest                        Tested Employee System
  8       Production practices          Professional Employee System

**Estimated duration:** Approximately 6--8 weeks with consistent
practice. Your actual completion time depends on how independently you
can implement and debug each phase.

# 5. Your Rules for Every Phase

For every topic, follow this process:

1.  Understand the concept.
2.  Understand why it exists.
3.  Understand the problem it solves.
4.  Study the folder and file responsibility.
5.  Trace how the files connect.
6.  Study a small code example.
7.  Try writing the code independently.
8.  Test normal and edge cases.
9.  Debug errors instead of copying fixes blindly.
10. Write Pytest tests when the phase requires them.
11. Complete the mini project.
12. Explain the architecture without looking at notes.

# 6. Final Engineering Rule

Do not confuse a large folder structure with professional engineering.

A professional project is not defined by the number of folders or lines
of code. It is defined by:

-   Correct separation of responsibilities
-   Clear dependency direction
-   Secure database operations
-   Reliable error handling
-   Testable business logic
-   Maintainable code
-   Good performance
-   Correct deployment practices

**Your target:** Become capable of designing the architecture, writing
each layer, connecting the layers, testing the application and debugging
it independently.

Start with Phase 1. Do not jump to Phase 5 just because the architecture
looks impressive.
