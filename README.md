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

### Day 1 – Environment Setup & Initial Configuration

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

This project is being developed step by step as part of my DevOps learning journey.