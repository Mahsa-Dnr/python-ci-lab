# Python CI Lab

A hands-on Python CI/CD lab using FastAPI, GitHub Actions, Docker, and GitHub Container Registry (GHCR).

This project demonstrates how to automate code quality checks, testing, security analysis, multi-platform Docker image builds, and container image publishing using GitHub Actions.

## Project Goals

- Build a small REST API using FastAPI.
- Automate Python code quality checks with Ruff.
- Run automated tests with pytest.
- Measure test coverage and enforce a minimum coverage threshold.
- Perform static application security testing with Bandit.
- Audit Python dependencies for known vulnerabilities with pip-audit.
- Build Docker images for AMD64 and ARM64 architectures.
- Publish multi-platform Docker images to GitHub Container Registry (GHCR).
- Learn GitHub Actions workflows, triggers, runners, jobs, steps, permissions, and secrets.

## Application

The application provides two endpoints.

### Health Check

`GET /health`

Example response:

```json
{
  "status": "healthy"
}
```

### Calculate

`GET /calculate?a=10&b=20`

Example response:

```json
{
  "result": 30
}
```

## Project Structure

```text
python-ci-lab/
├── .github/
│   └── workflows/
│       └── ci.yml
├── app/
│   └── main.py
├── tests/
│   └── test_main.py
├── .dockerignore
├── .gitignore
├── Dockerfile
├── requirements.txt
├── requirements-dev.txt
└── README.md
```

## Requirements

- Python 3.12 for the GitHub Actions CI environment
- Git
- Docker with Buildx for local container builds
- A GitHub account
- A GitHub repository
- GitHub Actions
- GitHub Container Registry (GHCR)

## Local Development

### 1. Clone the Repository

```bash
git clone https://github.com/Mahsa-Dnr/python-ci-lab.git
cd python-ci-lab
```

### 2. Create a Virtual Environment

```bash
python3 -m venv .venv
```

### 3. Activate the Virtual Environment

Linux:

```bash
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 4. Install Dependencies

Install application dependencies:

```bash
python -m pip install -r requirements.txt
```

Install development and testing dependencies:

```bash
python -m pip install -r requirements-dev.txt
```

### 5. Run the Application

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Open the following endpoints in a browser or API client:

- http://localhost:8000/health
- http://localhost:8000/calculate?a=10&b=20

Interactive API documentation:

- http://localhost:8000/docs

## Code Quality

Run Ruff lint checks:

```bash
ruff check .
```

Check code formatting:

```bash
ruff format --check .
```

## Testing

Run automated tests:

```bash
python -m pytest tests/ --verbose --cov=app --cov-report=term-missing --cov-fail-under=80
```

The pipeline requires at least 80% test coverage.

## Security Checks

### Static Application Security Testing

```bash
bandit -r app/
```

Bandit checks Python source code for common security issues.

### Software Composition Analysis

```bash
pip-audit -r requirements.txt
```

pip-audit checks project dependencies for known vulnerabilities.

## Docker

Build the application image:

```bash
docker build -t python-ci-lab .
```

Run the container:

```bash
docker run --rm -p 8000:8000 python-ci-lab
```

Access the application:

- http://localhost:8000/health
- http://localhost:8000/calculate?a=10&b=20

The Docker image uses Python 3.12 Slim and runs the application as a non-root user.

## Continuous Integration and Delivery

The GitHub Actions workflow is designed to automate:

1. Repository checkout
2. Python 3.12 setup
3. Dependency installation
4. Ruff lint checks
5. Ruff formatting checks
6. Automated tests and coverage validation
7. Bandit security analysis
8. Dependency vulnerability auditing
9. AMD64 Docker image build
10. ARM64 Docker image build
11. Container import smoke tests
12. Publishing architecture-specific images to GHCR
13. Creating and verifying a multi-platform image index

The workflow uses GitHub-hosted Ubuntu runners.

## Container Registry

The final multi-platform image is intended to be published to:

`ghcr.io/mahsa-dnr/python-ci-lab`

The published image will support AMD64 and ARM64 architectures.

## Learning Objectives

This lab provides practical experience with:

- Continuous Integration (CI)
- Continuous Delivery (CD)
- GitHub Actions workflow design
- GitHub-hosted runners
- YAML workflow configuration
- Automated testing
- Test coverage
- Static code analysis
- Dependency security auditing
- Docker image creation
- Multi-platform container builds
- QEMU and Docker Buildx
- GitHub Container Registry
- Workflow permissions and secrets

## Disclaimer

This is an educational CI/CD project.

The workflow is designed for learning automation and security practices. Additional controls, dependency pinning, container scanning, stronger testing, and production-specific security measures may be required before using a similar pipeline in a production environment.

