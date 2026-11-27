# Deployment Automation

A reusable CI/CD deployment template using GitHub Actions for automating application deployments.

## Features

- Automated deployment using GitHub Actions
- Feature branch and Pull Request workflow
- SSH-based server deployment
- Automatic frontend build
- Laravel backend deployment
- Database migrations
- Laravel cache management
- Queue and Supervisor restart
- Separate Development and Production deployment workflows

## Deployment Workflow

1. Create a feature branch from `main`.
2. Make code changes and push the branch.
3. Create a Pull Request into `main`.
4. Review and merge the Pull Request.
5. GitHub Actions automatically triggers deployment.
6. The application is deployed to the configured server.

## Project Structure

```text
deployment-automation/
├── .github/
│   └── workflows/
│       ├── deploy-dev.yml
│       └── deploy-production.yml
├── scripts/
│   └── deploy.sh
└── README.md
```

## Requirements

- GitHub Repository
- Linux Server with SSH access
- SSH authentication configured
- GitHub Actions Secrets configured
- Required PHP, Composer, Node.js and npm dependencies

## Security

- Never commit `.env` files.
- Store server credentials in GitHub Secrets.
- Use SSH keys for secure server access.
- Keep Development and Production environments separate.

## Important

Deployment scripts and workflows must be configured according to each project's folder structure, server paths and environment requirements.
