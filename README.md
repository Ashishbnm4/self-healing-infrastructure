# 🚀 Self-Healing Infrastructure using Prometheus, Alertmanager & Ansible

## 📌 Project Overview

This project aims to build a self-healing infrastructure system that automatically detects service failures, triggers alerts, and recovers failed services using automation.

The goal is to reduce manual intervention and improve infrastructure reliability through monitoring and automated recovery.

## 🛠️ Technologies & Tools

- Linux (Ubuntu 22.04)
- Docker & Docker Compose
- Prometheus
- Alertmanager
- Ansible
- Python
- Nginx
- Git & GitHub

## 🏗️ Planned Architecture

1. Prometheus monitors infrastructure metrics.
2. Alert rules detect service failures.
3. Alertmanager receives and manages alerts.
4. A Python webhook receiver triggers automation.
5. Ansible executes recovery playbooks.
6. Failed services are automatically restarted.

## 📂 Project Structure

```text
self-healing-infrastructure/
│
├── alertmanager/
│   └── alertmanager.yml
│
├── ansible/
│   ├── inventory
│   └── restart_nginx.yml
│
├── prometheus/
│   ├── prometheus.yml
│   └── alert_rules.yml
│
├── webhook/
│   ├── app.py
│   └── requirements.txt
│
├── docker-compose.yml
└── README.md
```

## 📅 Project Progress

### Environment Setup & Initial Configuration

**Completed:**

- Set up Ubuntu 22.04 using WSL.
- Installed and verified Docker.
- Installed Docker Compose.
- Installed Ansible.
- Installed Python and Git.
- Created the project directory structure.
- Created initial Docker Compose configuration.
- Configured initial Prometheus settings.
- Configured initial Alertmanager settings.

**Pending:**

- Configure VS Code to use Ubuntu (WSL) terminal.
- Launch and verify Docker containers.
- Configure Prometheus alert rules.
- Integrate Alertmanager with the Python webhook.
- Implement Ansible automated recovery.

## 🎯 Final Goal

Build a fully functional self-healing infrastructure that detects failures and automatically restores services without manual intervention.

HEAD
This project is being developed step by step as part of my DevOps learning journey.

This project is being developed step by step as part of my DevOps learning journey.
## Day 3 – Ansible Automation Setup

### Completed

- Created Python virtual environment for webhook development.
- Installed Flask for webhook integration.
- Created Ansible inventory.
- Created Nginx recovery playbook.
- Prepared automated Docker container restart.
- Added HTTP health-check verification using Ansible.
- Configured project Git ignore rules.

### Ansible Automation

The Ansible playbook is designed to:

1. Restart the Nginx Docker container.
2. Verify Nginx HTTP availability.
3. Retry health checks if the service is not immediately available.
4. Report successful infrastructure recovery.

### Next Steps

- Develop Python Flask webhook.
- Integrate Alertmanager with the webhook.
- Trigger Ansible automatically when Nginx fails.
- Test complete self-healing functionality.

 (Day 3: Add Ansible automation and webhook environment)
