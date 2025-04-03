[Coding Standard [Tania & Opin].pdf](https://github.com/user-attachments/files/19346342/Coding.Standard.Tania.Opin.pdf)

# Coding Standards For Global Medicare Connect

**1. Consistency**

   **1.1.** Consistency in coding refers to maintaining uniformity and coherence in
       coding styles, naming conventions, and formatting practices throughout
       development. It ensures that code remains structured and readable,
       promoting collaboration and ease of maintenance among multiple
       programmers working on a project.

**2. Naming Conventions**

**2.1. Variables**

● This project will be following snake casing for variables. It is a
          naming convention where variable names are written in lowercase
          and separated by underscores ( _ ). This improves readability and
          aligns with Python's PEP 8 style guide

**Example:**

          my_variable_name = "John"

**2.2. Constants**

● In Python, constants should be written in all uppercase letters with
          underscores ( _ ) separating words. Constants in Python are variables
          that should remain unchanged throughout execution. Python lacks
          built-in syntax for constants, relying on conventions.

**Example:**

          PI = 3. 14159
          DATABASE_NAME = "user_data"

**2.3. Functions**

● Function names should be lowercase, with words separated by
          underscores as necessary to improve readability. This is the same as variable naming conventions, which is snake casing. Camel case and Pascale case should be avoided in Python for writing function names.

**Example:**

           def calculate_total_price(price, tax_rate):
           return price + (price * tax_rate)

           def get_user_info(user_id):

           # Simulate fetching user info
           return {"id": user_id, "name": "John Doe"}

           def send_email_notification(recipient_email, subject, message):
           print(f"Sending email to {recipient_email}:
           {subject}")

**2.4. Classes**

● Class names should follow CapWords (PascalCase), meaning each
word starts with an uppercase letter and no underscores ( _ ) are
used.

● This improves readability and separates classes from functions and
variables.

**Example:**

           class UserProfile:

           def __init__(self, name, age):
           self.name = name
           self.age = age

**2.5. Packages and Modules**

● Modules should have short, all-lowercase names. Underscores can
be used in the module name if they improve readability.

● Python packages should also have short, all-lowercase names,
although using underscores is discouraged.

**Example:**

           #Good module names
           utils.py
           Data_processing.py #Uses an underscore for readability
           file_manager.py

**Example:**

            #Good package names
            myapp/__init__.py
            models.py
            views.py
            utils.py

**3. Comments and Documentation Best Practices** :

●**Docstrings** : Use triple quotes (""") to document modules, classes, functions, and methods. Follow PEP 257.

●**Inline Comments** : Explain _why_ non-obvious code exists, not _what_ it does.

●**Module-Level Comments** : Describe the purpose of the module and key components.

**Example:**

            # Module-level comment
            '''"
            This module handles user authentication and authorization.
            '''"
            def calculate_area (radius):
            '''"Calculate the area of a circle.

            Args:
                radius (float): Radius of the circle.

            Returns:
                float: Area of the circle.
            '''"

            return 3.14 * radius ** 2 # Inline comment: Using n ≥ 3.14 for simplicity

**4. Formatting and Indentation Key Points:**

● Follow **PEP 8** : 4-space indentation, max line length of 79 characters (72 for docstrings).

● Use **Black** or **autopep8** for automated formatting.

● Avoid mixing tabs and spaces.

**Example:**

            # Correct PEP 8 indentation
            def greet (name) :
                if name:
                    print (f"Hello, {name}")
                else:
                    print("Hello, World!")

**5. Error Handling Best Practices:**

● Use specific exceptions (e.g., ValueError, KeyError).

● Avoid bare except: clauses.

● Create custom exceptions for domain-specific errors.

**Examples:**

             # Try-except block
             try:
                 result = 10 / 0
             except ZeroDivisionError as e:
                 print(f"Error: {e}")

             # Custom exception
             class InvalidEmailError (Exception):
                  ''"Raised when an email format is invalid.""

             def validate_email(email):
                 if "@" not in email:
                     raise InvalidEmailError(f"{email} is invalid")

**6. Import Formatting Conventions:**

● Group imports in this order:

   1. Standard library
   2. Third-party packages
   3. Local modules

● Prefer absolute imports over relative ones.

● Avoid wildcard imports (from module import *).

**Example:**

             import os
             from sys import argv
             import requests
             from django.db import models
             from myapp.utils import helper_function

**7. URL Formatting Best Practices:**

● Use urllib.parse for URL manipulation.

● Store URLs in configuration files or environment variables.

● In web frameworks (e.g., Flask), use named route parameters.

**Example:**
             from urllib. parse import urljoin

             base_url = "https://api.example.com/v1/"
             endpoint = urljoin (base_url, "users")

             # Flask route with parameters
             @app. route("/user/<int:user_id›")
             def get_user(user_id) :
                 ...

**8. Template Style Frameworks** :

● **Django** : Use {% extends %} for inheritance; keep logic minimal.

● **Jinja2** (Flask): Prefer filters and macros over complex logic.

**Example (Django Template)** :

              <!-- base.html -->
              <html>
                <body>
                  {% block content %}{ endblock %}
                </body>
              </html>

              <!-- child.html -->
              {% extends "base.html" %}
              {% block content %}
                <h1>Welcome, { user }}</h1>
              {% endbLock %}

**9. Code Readability & Reusability Practices** :

●Follow **DRY (Don’t Repeat Yourself)**.

●Break code into small, reusable functions/modules.

●Use descriptive variable names (e.g., user_list instead of x).

**Example:**

              # Reusable utility function
              def format_name(first, last): 
                  return f"{last, {first}"

**10. Testing & Quality Assurance Standards** : 

● Write **unit tests** for functions and **integration tests** for workflows.

● Use pytest or unittest frameworks.

**Example (pytest)** :

              def test_addition():
                  assert add (2, 3) == 5

**11. Security Key Practices** :

● Validate and sanitize all user inputs.

● Avoid eval() and pickle for untrusted data.

● Use parameterized queries to prevent SQL injection.

**Example** :

              # Safe SQL with parameterization (using SQLAlchemy)
              result = db. session execute("SELECT * FROM users WHERE id = id", {"id": user_id})

**12. References**

    1. PEP 8 — Style Guide for Python Code
    2. Python Documentation
    3. The Hitchhiker’s Guide to Python
    4. OWASP Python Security Best Practices
    5. pytest Documentation


