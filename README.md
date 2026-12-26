# Quick Note Application

A simple one-page note app built with Flask, SQLite, HTML, CSS and JavaScript.

## Features

- Add notes without refreshing the page.
- View saved notes, newest first.
- Store notes in a local SQLite database.
- Reject empty notes on the server.
- Display notes using the `/notes` JSON API.

## Requirements

- Python 3.9 or newer
- pip

## Setup and run

1. Extract the project ZIP and open a terminal in the `quick_note_app` folder.
2. (Optional) Create and activate a virtual environment:

   ```bash
   python -m venv venv
   ```

   Windows:

   ```bash
   venv\Scripts\activate
   ```

   macOS/Linux:

   ```bash
   source venv/bin/activate
   ```

3. Install Flask:

   ```bash
   pip install -r requirements.txt
   ```

4. Start the application:

   ```bash
   python app.py
   ```

5. Open this address in your browser:

   http://127.0.0.1:5000

The `notes.db` SQLite database and its `notes` table are created automatically when the app starts for the first time.

## API endpoints

### `POST /notes`

Request JSON:

```json
{
  "text": "My first note"
}
```

Returns the saved note as JSON. An empty or whitespace-only note receives HTTP `400`.

### `GET /notes`

Returns all notes as a JSON array, newest first.

## Project structure

```text
quick_note_app/
├── app.py
├── requirements.txt
├── README.md
└── templates/
    └── index.html
```
