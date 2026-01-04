# Todo In-Memory Python Console App

A command-line todo application that stores tasks in memory. This application supports basic todo operations: Add, View, Update, Delete, and Mark as Complete/Incomplete.

## Setup

1. Make sure you have Python 3.13+ installed on your system
2. Install UV if you don't have it already:
   ```bash
   pip install uv
   ```
3. Create a virtual environment:
   ```bash
   uv venv .venv
   ```
4. Activate the virtual environment:
   - On Windows:
     ```bash
     .venv\Scripts\activate
     ```
   - On macOS/Linux:
     ```bash
     source .venv/bin/activate
     ```
5. Run the application:
   ```bash
   python main.py
   ```

## Features

- Add tasks with title and description
- View all tasks with status indicators
- Update task details
- Delete tasks by ID
- Mark tasks as complete/incomplete
- In-memory storage (data is not persisted between sessions)

## Usage

The application provides a menu-driven interface:
1. Add Task - Create new tasks with title and description
2. View Tasks - List all tasks with completion status ([X] for complete, [ ] for incomplete)
3. Update Task - Modify existing task details
4. Delete Task - Remove tasks by ID
5. Mark Toggle - Toggle completion status of tasks
6. Exit - Quit the application

## Architecture

- `src/models.py` - Task dataclass definition
- `src/services.py` - Business logic and task management functions
- `src/cli.py` - Command-line interface and menu system
- `main.py` - Application entry point