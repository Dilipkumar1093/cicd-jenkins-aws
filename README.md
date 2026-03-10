# 🚀 CI/CD Pipeline — Jenkins & AWS ECS

Automated CI/CD pipeline for a containerized Python microservice using **Jenkins**, **Docker**, and **AWS ECS**. Reduces deployment time from 45 minutes to under 8 minutes with full blue/green deployment support.

---

## 🏗️ Architecture

```
GitHub Push
    │
    ▼
Jenkins Pipeline
    ├── 1. Checkout Code
    ├── 2. Run Unit Tests (pytest)
    ├── 3. Static Analysis (flake8 + bandit)
    ├── 4. Build Docker Image
    ├── 5. Push to Amazon ECR
    ├── 6. Deploy to ECS (Blue/Green)
    └── 7. Health Check + Slack Notification
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Jenkins | Pipeline orchestration |
| Docker | Containerization |
| Amazon ECR | Container registry |
| Amazon ECS (Fargate) | Container hosting |
| AWS ALB | Load balancing + health checks |
| Slack | Deployment notifications |
| pytest | Unit testing |
| flake8 / bandit | Code quality & security |

---

## 📁 Project Structure

```
cicd-jenkins-aws/
├── Jenkinsfile              # Full CI/CD pipeline definition
├── Dockerfile               # Multi-stage production Docker image
├── docker-compose.yml       # Local development environment
├── app/
│   ├── main.py              # Application entry point
│   └── health.py            # Health check endpoint
├── tests/
│   └── test_main.py         # Unit tests
├── scripts/
│   └── update_task_def.py   # ECS task definition updater
└── README.md
```

---

## ⚙️ Prerequisites

- Jenkins with plugins: AWS Steps, Docker Pipeline, Slack Notification
- AWS credentials configured in Jenkins credentials store
- Amazon ECR repository created
- ECS cluster and service pre-configured

---

## 🚀 Pipeline Stages

### 1. Checkout
Clones the repository from GitHub using the configured SCM credentials.

### 2. Run Tests
Executes the full test suite with pytest and generates coverage reports.

```bash
pytest tests/ --junitxml=test-results.xml --cov=app --cov-report=xml
```

### 3. Static Code Analysis
Runs flake8 for code style and bandit for security vulnerabilities.

### 4. Build Docker Image
Builds a multi-stage Docker image tagged with the build number.

```bash
docker build -t ${ECR_REGISTRY}/${ECR_REPO}:${IMAGE_TAG} .
```

### 5. Push to ECR
Authenticates with AWS and pushes the image to Amazon ECR.

### 6. Deploy to ECS
Registers a new task definition and triggers a blue/green deployment on ECS Fargate.

### 7. Health Check
Validates the deployment by hitting the `/health` endpoint with a 200 response check.

---

## 🏃 Running Locally

```bash
# Clone the repo
git clone https://github.com/yourusername/cicd-jenkins-aws.git
cd cicd-jenkins-aws

# Start all services
docker-compose up --build

# App available at: http://localhost:8000
# Health check: http://localhost:8000/health
```

---

## 📊 Results

| Metric | Before | After |
|--------|--------|-------|
| Deployment Time | ~45 minutes | ~8 minutes |
| Manual Steps | 12 | 0 |
| Test Coverage | None | 85%+ |
| Rollback Time | ~30 minutes | ~2 minutes |

---

## 👤 Author
**Dilipkumar J.** — Senior DevOps & Cloud Engineer
[Upwork Profile](https://www.upwork.com/freelancers/~0150e0f7f688ca6d64)
