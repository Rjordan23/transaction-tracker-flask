# Financial Transaction Recorder (Flask CRUD Lab)

A hands on Flask CRUD web application built as part of a Cognitive Class lab. The app implements Create, Read, Update, and Delete operations for recording financial transactions using server side rendering with Jinja templates.

## Features

* View all transactions
* Add new transactions
* Edit existing transactions
* Delete transactions
* Search transactions
* Server side rendering with Jinja templates
* Simple in memory data storage (no database required)

## Tech Stack

* Python 3.11
* Flask
* Jinja2 Templates
* HTML / CSS

## Project Structure

```
obmnl-flask_assignment/
│
├── app.py
├── requirements.txt
├── README.md
│
└── templates/
    ├── transactions.html
    ├── form.html
    ├── edit.html
    └── search.html
```

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/transaction-tracker-flask.git
cd transaction-tracker-flask/obmnl-flask_assignment
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Virtual Environment

Windows (PowerShell):

```powershell
venv\Scripts\activate
```

macOS / Linux:

```bash
source venv/bin/activate
```

### 4. Install Dependencies

If a requirements file exists:

```bash
pip install -r requirements.txt
```

Otherwise install Flask directly:

```bash
pip install flask
```

## Running the Application

Start the Flask development server:

```bash
python app.py
```

Open your browser and navigate to:

```
http://127.0.0.1:5000/
```

## Application Routes

| Route          | Description                  |
| -------------- | ---------------------------- |
| `/`            | View all transactions        |
| `/add`         | Add a new transaction        |
| `/edit/<id>`   | Edit an existing transaction |
| `/delete/<id>` | Delete a transaction         |
| `/search`      | Search transactions          |

## Notes

* Data is stored in memory and resets when the server restarts
* This project is intended for learning and demonstration purposes
* No database or authentication is implemented

## Future Improvements

* Persistent database integration (SQLite or PostgreSQL)
* REST API endpoints
* User authentication
* Input validation and error handling
* Improved UI styling
* Deployment to a cloud hosting platform

## License

This project is open source and available under the MIT License.
