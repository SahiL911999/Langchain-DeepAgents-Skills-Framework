---
name: app-dockerization
description: Use this skill for requests related to containerizing applications; it provides a structured approach to creating Dockerfiles and related configuration.
---

# App Dockerization Skill

This skill provides a structured approach to analyzing a codebase and generating the necessary Docker configuration files (`Dockerfile`, `.dockerignore`). It emphasizes analyzing the tech stack, optimizing image size, and providing clear build instructions.

## When to Use This Skill

Use this skill when you need to:
- Create a `Dockerfile` for a specific project or language (Python, Node, Go, etc.).
- Generate a `.dockerignore` file to prevent unnecessary file uploads.
- "Dockerize" an existing application workspace.
- Provide instructions on how to build and run the container.

## Dockerization Process

### Step 1: Analyze Codebase

Before writing any files, you MUST:

1.  **Inspect the directory** - Use `ls` (if available) or existing context to list files.
2.  **Identify the Tech Stack** - Look for key dependency files:
    * `requirements.txt` or `pyproject.toml` (Python)
    * `package.json` (Node.js)
    * `go.mod` (Go)
    * `pom.xml` (Java)
3.  **Identify the Entry Point** - Find the main script (e.g., `app.py`, `index.js`, `main.go`).

### Step 2: Create Docker Configuration

Based on your analysis, generate the required files:

1.  **Create `.dockerignore`** - Use the `write_file` tool to create `.dockerignore`.
    * **Content**: Exclude `node_modules`, `__pycache__`, `.git`, `.env`, and local virtual environments.

2.  **Create `Dockerfile`** - Use the `write_file` tool to create `Dockerfile`.
    * **Base Image**: Use a specific, slim version (e.g., `python:3.9-slim`, `node:18-alpine`).
    * **Workdir**: Set a working directory (e.g., `/app`).
    * **Dependencies**: Copy dependency files *first* and install them (for layer caching).
    * **Source Code**: Copy the rest of the application code.
    * **Command**: Define the correct `CMD` or `ENTRYPOINT`.

### Step 3: Verify and Instruct

After creating the files:

1.  **Verify creation** - Ensure `Dockerfile` and `.dockerignore` exist in the root of the project.

2.  **Write Build Instructions** - Use `write_file` to create `DOCKER_INSTRUCTIONS.md`.
    * Include the exact command to build the image (e.g., `docker build -t myapp .`).
    * Include the command to run the container (mapping ports if necessary).

## Available Tools

You have access to:
- **write_file**: Save the Dockerfile, .dockerignore, and instructions.
- **read_file**: Read dependency files (like requirements.txt) to ensure you install the right packages.
- **internet_search**: Use this ONLY if you need to look up specific base image tags or installation commands.

## Best Practices

- **Relative Paths Only** - Always write to `Dockerfile`, NEVER `/home/user/Dockerfile`.
- **Layer Caching** - Always copy dependency files (`requirements.txt`, `package.json`) before copying the full source code.
- **Security** - Never copy `.env` files into the image; use `.dockerignore`.
- **Minimal Images** - Prefer `slim` or `alpine` base images to keep the size down.