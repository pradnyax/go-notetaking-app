# Go CLI Note-Taking App

A lightweight Command-Line Interface (CLI) application built in Go (Golang) that captures user notes from the terminal, validates the input, and persists them locally as structured JSON files.

## Features

- **Interactive CLI:** Reads multi-word titles and content cleanly across Windows, macOS, and Linux.
- **Input Validation:** Prevents saving empty notes using Go's standard error handling.
- **JSON Persistence:** Automatically serializes notes with timestamps (`created_at`) and saves them as sanitized `.json` files (e.g., `"Meeting Notes"` → `meeting_notes.json`).
- **Modular Structure:** Separates application entry point (`main`) from core note logic (`note` package).

## Project Structure

```text
.
├── go.mod
├── main.go          # Entry point and CLI input handling
└── note/
    └── note.go      # Note struct, validation, display, and JSON file persistence
```

<!-- 
Feature:
- Create and manage a **single note** (at the moment)
- Save and load the note using a `.json` file.
-->
