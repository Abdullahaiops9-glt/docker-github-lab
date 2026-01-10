Docker + GitHub Actions CI/CD Lab

This project demonstrates how to build a Dockerized Python Flask application hosted on GitHub and automatically build Docker images using GitHub Actions.

🧠 What This Lab Covers

Docker image creation

Flask application containerization

GitHub repository management

GitHub Actions CI/CD automation

Common Git & Docker troubleshooting

📂 Project Structure
docker-github-lab/
├── Dockerfile
├── app.py
├── README.md
├── LICENSE
└── .github/
    └── workflows/
        └── docker-image.yml

🐍 Flask Application (app.py)
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello():
    return "Hello, Docker!"

if __name__ == '__main__':
    app.run(host='0.0.0.0')

🐳 Dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY . /app
RUN pip install flask
EXPOSE 5000
CMD ["python", "app.py"]

🚀 Build & Run Locally
docker build -t my-flask-app .
docker run -p 5000:5000 my-flask-app


Open browser:

http://localhost:5000

⚙️ GitHub Actions Workflow

- mkdir -p .github/workflows

- nano .github/workflows/docker-image.yml

### Workflow File for Linux based Terminal
The CI workflow is defined at:   
    .github/workflows/docker-image.yml

### Commit Used to Add CI/CD Workflow
The GitHub Actions workflow was added using the following commit:

    git commit -m "Add GitHub Actions workflow for Docker build"

### What the Workflow Does
- Triggers on every push or pull request to `main`
- Checks out the repository
- Sets up Docker Buildx
- Builds the Docker image using the Dockerfile
- Verifies Docker build automation without pushing the image


❗ Common Errors & Fixes
Git Commit Error
Author identity unknown


Fix:

git config --global user.name "Abdullah"
git config --global user.email "your-email@example.com"

tree Command Not Found

Install it:

sudo apt update
sudo apt install tree -y

🎯 Learning Outcomes

Docker fundamentals

CI/CD automation with GitHub Actions

Git troubleshooting

Project structuring best practices

🔮 Future Improvements

Push images to Docker Hub / AWS ECR

Add GitLab CI pipeline

Kubernetes deployment

Environment-based builds

