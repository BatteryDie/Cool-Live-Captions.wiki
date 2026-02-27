Cool Live Captions manages .april model files (local and online). This page documents how to import, store, update, and troubleshoot models.

---

## Overview

The Model Manager is responsible for discovering, loading, and updating .april models used by Cool Live Captions. It supports:

- Local models you add from disk or via the app UI.
- Remote models listed in a JSON manifest that the app can download and update.

All models must be in the .april format.

---

## Local models

You can add local .april models in two ways:

1. Import from the Cool Live Captions app
   - Open Model Manager > click "Import local model..." > select a `.april` file.
   - The app will copy the file into the models directory and register it.

2. Drag & drop into the models folder
   - Place the `.april` file into the models folder for your OS (see Locations below).
   - Close and re-open Model Manager (or use Model > Reload) so the app discovers the new file.

---

## Locations

Default model directories by OS:

- Windows: `%LOCALAPPDATA%/coollivecaptions/models`
- macOS: `~/Library/Application Support/com.batterydie.coollivecaptions/models`
- Linux: `~/.coollivecaptions/models`

---

## Online models

Cool Live Captions can download and update models using a remote manifest (JSON). The manifest is a JSON array of model objects. Each entry describes a model available for download and optionally updating.

Recommended manifest schema (fields):

- id (string): unique identifier
- name (string): human-friendly display name
- version (string): semantic or numeric version
- author (string): author/maintainer
- language (string): language code (e.g., `en`, `fr`)
- description (string): short description
- url (string): direct URL to the `.april` file
- url_website (string): optional website with more info
- filename (string): expected filename after download
- size_bytes (number): file size in bytes (helps show progress)
- release_date (string, optional): ISO 8601 date (helps sorting)

Example manifest
```json
[
  {
    "id": "example-english-1.0",
    "name": "Example English Model",
    "version": "1.0",
    "author": "Example Author One",
    "language": "en",
    "description": "Trained on clean speech with punctuation; good for general use.",
    "url": "http://localhost:8000/models/example_english.april",
    "url_website": "https://localhost:8000/models.html",
    "filename": "example_english.april",
    "size_bytes": 328789000,
    "sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
    "release_date": "2026-01-15T12:00:00Z"
  },
  {
    "id": "example-french-0.1",
    "name": "Example French Model (dev)",
    "version": "0.1",
    "author": "Example Author Two",
    "language": "fr",
    "description": "Development build; expect reduced accuracy on noisy audio.",
    "url": "http://localhost:8000/models/example_french_dev.april",
    "url_website": "https://localhost:8000/models.html",
    "filename": "example_french_dev.april",
    "size_bytes": 328789000
  }
]
```

To test your local manifest, start the Cool Live Captions app with the `--dev-manifest` argument. Host your manifest JSON at `http://localhost:8000/manifest.json` using any web server of your choice.