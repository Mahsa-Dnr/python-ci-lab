# Python CI/CD Lab

[![Python CI Pipeline](https://github.com/Mahsa-Dnr/python-ci-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/Mahsa-Dnr/python-ci-lab/actions/workflows/ci.yml)

A hands-on CI/CD project that automates the validation, testing, security analysis, and multi-platform container delivery of a Python application using GitHub Actions, Docker, and GitHub Container Registry (GHCR).

## Overview

This repository contains a small REST API built with FastAPI and an automated GitHub Actions pipeline.

The pipeline performs the following tasks:

- Validates Python code using Ruff.
- Runs automated tests with pytest and enforces a minimum coverage threshold of 80%.
- Performs source code security analysis using Bandit.
- Audits runtime dependencies using pip-audit.
- Builds Docker images for AMD64 and ARM64 architectures.
- Runs import smoke tests against both container images.
- Publishes multi-platform images to GitHub Container Registry.

## Architecture

The CI/CD workflow runs in a single job on a GitHub-hosted Ubuntu runner. All steps execute sequentially.

```mermaid
flowchart TD
    A[GitHub Event] --> B[Ubuntu Runner]
    B --> C[Checkout Repository]
    C --> D[Set up Python 3.12]
    D --> E[Install Dependencies]
    E --> F[Ruff Lint and Format]
    F --> G[Pytest and Coverage]
    G --> H[Bandit and pip-audit]
    H --> I[Configure QEMU and Buildx]
    I --> J[Build AMD64 Image]
    J --> K[Build ARM64 Image]
    K --> L[Run Image Smoke Tests]
    L --> M{Main Branch Push or Manual Run?}
    M -->|Yes| N[Push Images to GHCR]
    N --> O[Create Multi-platform Image Index]
    O --> P[Verify Published Manifest]
    M -->|No| Q[Finish Without Publishing]
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.12 | Application runtime and CI environment |
| FastAPI | REST API framework |
| Uvicorn | ASGI server |
| Pytest | Automated testing |
| Pytest-cov | Test coverage |
| Ruff | Linting and formatting |
| Bandit | Python source code security analysis |
| pip-audit | Dependency vulnerability auditing |
| Docker | Containerization |
| Docker Buildx | Multi-platform image builds |
| QEMU | ARM64 emulation |
| GitHub Actions | CI/CD automation |
| GitHub Container Registry | Container image storage |

## Project Structure

```text
python-ci-lab/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── app/
│   └── main.py
│
├── tests/
│   └── test_main.py
│
├── .dockerignore
├── .gitignore
├── Dockerfile
├── requirements.txt
├── requirements-dev.txt
└── README.md
```

## Application

The FastAPI application exposes two GET endpoints.

| Endpoint | Description |
|---|---|
| `/health` | Returns the application health status |
| `/calculate?a=10&b=20` | Returns the sum of two integers |

### Health Check

**Request**

```http
GET /health
```

**Response**

```json
{
  "status": "healthy"
}
```

### Calculate

**Request**

```http
GET /calculate?a=10&b=20
```

**Response**

```json
{
  "result": 30
}
```

## Local Development

### Prerequisites

- Python 3.12
- Git
- pip

### 1. Clone the repository

```bash
git clone https://github.com/Mahsa-Dnr/python-ci-lab.git
cd python-ci-lab
```

### 2. Create a virtual environment

```bash
python3.12 -m venv .venv
```

### 3. Activate the virtual environment

**Linux / macOS**

```bash
source .venv/bin/activate
```

**Windows PowerShell**

```powershell
.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

Install application dependencies:

```bash
python -m pip install -r requirements.txt
```

Install development and testing dependencies:

```bash
python -m pip install -r requirements-dev.txt
```

### 5. Run the application

```bash
uvicorn app.main:app --reload
```

The application is available at:

- Health check: http://127.0.0.1:8000/health
- Calculation: http://127.0.0.1:8000/calculate?a=10&b=20
- Interactive API documentation: http://127.0.0.1:8000/docs

## Code Quality and Testing

The following commands are used by the CI workflow.

### Linting

```bash
ruff check .
```

### Formatting validation

```bash
ruff format --check .
```

### Automated tests and coverage

```bash
python -m pytest tests/ --verbose --cov=app --cov-report=term-missing --cov-fail-under=80
```

The test suite checks both API endpoints and requires at least 80% code coverage.

## Security Checks

### Static Application Security Testing

Bandit scans the application source code for common security issues.

```bash
bandit -r app/
```

### Dependency Vulnerability Auditing

pip-audit checks the runtime dependencies listed in `requirements.txt` for known vulnerabilities.

```bash
pip-audit -r requirements.txt
```

## Docker

The application is packaged in a Docker image based on `python:3.12-slim`.

The Dockerfile:

- Sets `/app` as the working directory.
- Installs runtime dependencies from `requirements.txt`.
- Configures Python environment variables.
- Creates a dedicated system user.
- Runs the application as a non-root user.
- Exposes port `8000`.

### Build the image

```bash
docker build -t python-ci-lab .
```

### Run the container

```bash
docker run --rm -p 8000:8000 python-ci-lab
```

The application can then be accessed at:

http://localhost:8000/health

## GitHub Actions Workflow

The CI/CD workflow is defined in:

`.github/workflows/ci.yml`

### Workflow Triggers

| Event | Configuration |
|---|---|
| Push | `main`, `develop`, and `feature/**` |
| Pull request | `main` and `develop` |
| Manual execution | `workflow_dispatch` |
| Scheduled execution | Every Monday at 02:00 UTC |

### Pipeline Execution

The workflow contains one job:

- **Job ID:** `ci`
- **Job name:** `Validate, Build and Publish`
- **Runner:** `ubuntu-latest`
- **Timeout:** 30 minutes

The job executes the following steps:

1. Checks out the repository using `actions/checkout@v6` with persisted credentials disabled.
2. Sets up Python 3.12 using `actions/setup-python@v6`.
3. Installs runtime and development dependencies.
4. Runs Ruff lint checks.
5. Validates code formatting.
6. Runs pytest with the 80% coverage requirement.
7. Runs Bandit against the `app/` directory.
8. Audits runtime dependencies using pip-audit.
9. Defines the container image name and commit SHA tag.
10. Configures QEMU for ARM64 emulation.
11. Sets up Docker Buildx.
12. Builds the AMD64 image.
13. Builds the ARM64 image.
14. Runs an import smoke test against each image.
15. Logs in to GHCR when publishing conditions are met.
16. Pushes the AMD64 and ARM64 images.
17. Creates a multi-platform image index with commit SHA and `latest` tags.
18. Verifies the published image manifests.
19. Logs out of GHCR.

### Image Publishing Conditions

Container images are published only when both conditions are satisfied:

- The workflow runs on the `main` branch.
- The event is either a `push` or `workflow_dispatch`.

Other workflow executions perform validation, image builds, and smoke tests without publishing images.

## GitHub Container Registry

The multi-platform Docker images are published to GitHub Container Registry.

**Package:** [python-ci-lab on GHCR](https://github.com/Mahsa-Dnr/python-ci-lab/pkgs/container/python-ci-lab)

**Image name:**

```text
ghcr.io/mahsa-dnr/python-ci-lab
```

### Published Tags

- **Commit SHA:** Identifies the source commit associated with the published image.
- **latest:** Identifies the latest published multi-platform image.

Pull the latest image:

```bash
docker pull ghcr.io/mahsa-dnr/python-ci-lab:latest
```

### Published Architectures

The published image index has been verified to contain both architectures:

- `linux/amd64`
- `linux/arm64`
