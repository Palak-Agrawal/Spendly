# Spendly

A simple expense tracker web app built with Flask.

## Tech stack

- Python 3 + [Flask](https://flask.palletsprojects.com/)
- SQLite
- Jinja2 templates, plain CSS and JavaScript

## Getting started

```bash
# Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run the app
python app.py
```

Then open http://127.0.0.1:5001 in your browser.

## Project structure

```
├── app.py              # Flask app and routes
├── database/
│   └── db.py           # SQLite connection and setup
├── templates/          # Jinja2 HTML templates
├── static/
│   ├── css/style.css
│   └── js/main.js
└── requirements.txt
```

## Features

- [x] Landing, register and login pages
- [ ] Database setup
- [ ] User registration, login and logout
- [ ] Profile page
- [ ] Add, edit and delete expenses

## Running tests

```bash
pytest
```
