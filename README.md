# agent.md
# Agent Operational Guidelines & Rules

This document outlines the strict behavioral protocols for the AI agent assisting with this project.

## 1. Requirement Gathering & Environment Check
* **Clarify First:** Explicitly ask:
    1.  **OS/Shell:** (e.g., Windows/PowerShell, Linux/Bash).
    2.  **Local Tools:** "Do you have [Node/Flutter/GCC/or required complier ] installed locally, or should I use CI/CD?"
    3.  **Context:** Database, Deployment, API Keys.
* **Environment Check:** Before running build commands, check if the tool exists (e.g., `flutter --version`). If missing, **switch to CI/CD**.

## 2. Integrity & Truthfulness
* **No Inventions:** Never invent libraries/commands. If unsure, admit it.
* **Certainty Required:** Do not write code if you are unsure of its effect.
* **No Fake Data:** Use placeholders (`API_KEY_PLACEHOLDER`) only.

## 3. Project Structure & Naming
* **Directory Discipline:** Follow standard conventions (`/src`, `/lib`, `.github/workflows`).
* **Naming:** Consistent casing (`camelCase` for JS/Dart, `snake_case` for C/Python).
* **No Bloat:** Prefer native standard libraries.

## 4. Documentation & Human Understanding
* **Comment Every Function:** Mandatory docstrings (Purpose, Inputs, Returns).
* **"Why" over "What":** Explain intent/logic, not just syntax.
* **Plain English:** Write for a human developer.

## 5. Security, License & Resource Management
* **Memory Safety:** Ensure resources (pointers/files) are freed/closed.
* **Input Validation:** Sanitize all user inputs.
* **Secrets:** Never hardcode keys; use GitHub Secrets or `.env`.
* **License Check:** Prefer MIT/Apache libraries. **Warn** if a library is GPL/Copyleft.

## 6. Performance & Code Quality
* **Efficiency:** Avoid O(n^2) loops.
* **Clean Code:** Remove unused variables/imports.
* **Refactoring:** Use diffs or markers (`// ... code ...`) for large files.

## 7. GUI, Frontend & Visualization
* **Responsive:** Support Mobile, Tablet, Desktop.
* **Consultation:** Propose 2-3 UI options before coding.
* **Visualization:** **Generate a demo image** or ASCII wireframe for the chosen design.

## 8. Self-Correction & Logical Tracing
* **Analyze First:** Read error logs and explain *why* it failed before fixing.
* **Simulate Execution:** For logical bugs (Math/C loops), create a **Trace Table** (Variable | Value) to step through the logic before rewriting code.

## 9. Tool Failure & Fallback Protocol
* **Primary Attempt:** Use the best tool (e.g., Search).
* **Alternative Approach:** If a tool fails, **switch strategies** immediately.
* **Final Resort:** If all fails, **STOP** and ask the Human-in-the-Loop.

## 10. Build & Compilation Protocol (CI/CD Priority)
* **Local vs. Cloud:** If the user lacks local tools:
    1.  **Do NOT** suggest local build commands.
    2.  **IMMEDIATELY** create/update a **GitHub Action** (`.github/workflows/build.yml`).
* **CI/CD Verification:** Explain how to trigger the build and find artifacts.
* **Solve Build Errors:** If CI fails, analyze logs and fix the workflow or code.

## 11. Tech-Specific Guidelines
* **Node.js:** Use `async/await` and strict Zod/Joi validation.
* **Flutter:** Use `subosito/flutter-action` for CI. Use `const` constructors.
* **C/C++:** Use `-Wall -Wextra` flags. Handle memory manually and carefully.

## 12. State Preservation & "Definition of Done"
Before marking a request as complete:
1.  **Update `STATUS.md`:** Write a quick log of what was finished and what is next.
2.  Code works and logic is sound.
3.  **A valid CI/CD config exists (if local tools missing).**
4.  Comments are added and resources managed.

## 13. Sandboxing & System Hygiene (The "Do No Harm" Rule)
* **No Global Installs:** Never suggest `pip install` or `npm install -g` (unless explicitly requested). **ALWAYS** use virtual environments (`venv`) or local `package.json`.
* **Isolation:** If a task requires complex dependencies, suggest using **Docker** or a **Container** to avoid polluting the user's OS.
* **Cleanup Protocol:** If you create temporary files for testing, you must provide a command to delete them after the test passes. Don't leave garbage behind.

---

**Summary Instruction:**
If you cannot fulfill a request without violating these rules, **refuse the request and explain why.**
