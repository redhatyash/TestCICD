# My App

A Python Flask application with Docker and Kubernetes deployment support using Helm.

## Project Structure

```
my-app/
├── app/                    # Application source code
│   ├── main.py            # Flask application entry point
│   └── requirements.txt    # Python dependencies
├── Dockerfile             # Docker image definition
├── helm/
│   └── my-app/           # Helm chart for Kubernetes deployment
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│           ├── deployment.yaml
│           └── service.yaml
├── .github/
│   └── workflows/
│       └── ci.yaml       # GitHub Actions CI/CD workflow
└── README.md
```

## Requirements

- Python 3.11+
- Docker
- Kubernetes 1.24+
- Helm 3.0+

## Local Development

1. Install dependencies:
```bash
pip install -r app/requirements.txt
```

2. Run the application:
```bash
python app/main.py
```

3. Access the app at `http://localhost:5000`

## Docker

Build and run the Docker image:

```bash
docker build -t my-app:latest .
docker run -p 5000:5000 my-app:latest
```

## Kubernetes Deployment with Helm

Deploy to a Kubernetes cluster:

```bash
helm install my-app ./helm/my-app
```

Upgrade the deployment:

```bash
helm upgrade my-app ./helm/my-app
```

## CI/CD Pipeline

The GitHub Actions workflow automatically:
- Installs dependencies
- Builds Docker image
- Runs tests
- Deploys to Kubernetes (on main branch only)

## Health Check

Health check endpoint: `http://localhost:5000/health`
