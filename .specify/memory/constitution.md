<!--
Sync Impact Report:
Version change: N/A (initial creation) → 1.0.0
List of modified principles: N/A (new constitution)
Added sections: All sections (new constitution)
Removed sections: None
Templates requiring updates: ✅ N/A (this is the first version)
Follow-up TODOs: None
-->
# Todo In-Memory Python Console App Constitution

## Core Principles

### I. Spec-Driven First
Every feature and implementation must follow the Specify → Plan → Tasks → Implement cycle. No manual code writing is allowed without proper specifications. Specifications must be refined until Claude Code can generate the implementation correctly.

### II. Agentic Workflow
Leverage Claude Code and Spec-Kit Plus for all development tasks. Use subagents where applicable for reusable intelligence. Maintain a clear separation between business logic understanding and technical implementation.

### III. Simplicity (NON-NEGOTIABLE)
Implement with in-memory storage using only Python standard library. No external dependencies beyond what's required for basic functionality. Use simple data structures like lists and dictionaries with auto-incrementing IDs.

### IV. Clean Code Principles
Follow PEP 8 standards, maintain modular code with proper docstrings, and implement user-friendly error handling. Code must be readable and maintainable with clear separation of concerns.

### V. Basic Features Implementation
Implement exactly 5 core features: Add task (with title/description), Delete task (by ID), Update task details, View task list (with status indicators), Mark tasks as complete/incomplete.

### VI. Proper Python Project Structure
Maintain standard Python project structure with organized source code in /src, proper configuration, and clear separation of concerns between modules.

## Constraints

Python 3.13+ is required for this project. Use UV for project management and dependency handling. Implement in-memory storage using Python lists/dictionaries with auto-incrementing task IDs. Use a continuous menu loop for the console interface. No external dependencies beyond Python standard library.

## Development Workflow

Follow Spec-Driven Development methodology strictly. Create specifications before any implementation work. Use the Spec-Kit Plus framework to generate plans and tasks. Implement through Claude Code's agentic capabilities rather than manual coding. Each feature must have clear acceptance criteria before implementation.

## Governance

This constitution governs all development practices for the Todo In-Memory Python Console App. All code changes must align with these principles. Amendments require documentation of the change and its impact on existing functionality. All implementations must pass through the Spec-Plan-Tasks-Implement cycle.

**Version**: 1.0.0 | **Ratified**: 2026-01-05 | **Last Amended**: 2026-01-05