Flaskr Frontend Redesign
========================

Project Overview
----------------

Flaskr Frontend Redesign is a modern, responsive blog application built with
Flask. This project refreshes the tutorial application's presentation with
HTML, CSS, and Jinja2 templates while preserving the original Flask backend
functionality.

Key Features
------------

* User registration, login, and logout.
* Create, view, edit, and delete blog posts.
* Authentication-protected post actions and author-based edit and delete
  controls.
* Responsive navigation, post cards, and forms.
* A blue, white, and lavender gradient design with navy headings, soft card
  shadows, and rounded corners.

Technologies Used
-----------------

* Python
* Flask
* HTML5
* CSS3
* Jinja2
* SQLite
* Git and GitHub

Project Structure
-----------------

.. code-block:: text

   Flaskr-Frontend-Redesign/
   |-- flaskr/
   |   |-- __init__.py       Application factory and setup
   |   |-- auth.py           Registration and authentication views
   |   |-- blog.py           Blog post views
   |   |-- db.py             SQLite database helpers
   |   |-- schema.sql        Database schema
   |   |-- static/
   |   |   `-- style.css     Frontend styles and responsive layout
   |   `-- templates/
   |       |-- base.html
   |       |-- auth/
   |       |   |-- login.html
   |       |   `-- register.html
   |       `-- blog/
   |           |-- create.html
   |           |-- index.html
   |           `-- update.html
   |-- tests/
   |-- LICENSE.txt
   |-- pyproject.toml
   `-- README.rst

Installation Instructions (Windows PowerShell)
-----------------------------------------------

Run these commands from the project root in PowerShell:

.. code-block:: powershell

   py -3 -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -e .
   flask --app flaskr init-db
   flask --app flaskr run --debug

Open the application at `http://127.0.0.1:5000 <http://127.0.0.1:5000>`_.

Testing
-------

Install the project's test extra and run the test suite from the project root:

.. code-block:: powershell

   pip install -e ".[test]"
   pytest

The existing test suite includes coverage for application setup, database
initialization, registration and authentication, blog routes, author access
controls, and post creation, editing, validation, and deletion. These are the
areas covered by the tests; this README does not report a test run or claim
that the tests have passed.

Author and Attribution
----------------------

This repository is a frontend redesign of the Flask tutorial's Flaskr blog
application by Pallets. The redesign updates the HTML and CSS presentation;
the tutorial backend functionality is preserved.

The original Pallets copyright notice and BSD 3-Clause license are retained in
``LICENSE.txt``. See that file for the full license text.
