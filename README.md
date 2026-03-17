# 🚀 Self-Healing Infrastructure using Ansible

## 📌 Overview

This project demonstrates a **self-healing automation system** using Ansible.
It automatically detects service failures and restores them without manual intervention.

---

## 🎯 Objective

To simulate real-world DevOps scenarios where systems:

* Detect failures
* Take corrective action
* Log events for observability

---

## 🏗️ Architecture

* **Ansible Master (Control Node)**
* **Multiple Managed Nodes (EC2 instances)**
* Communication via **SSH (private IPs)**

---

## ⚙️ Features

* 🔍 Service health check (`systemctl is-active`)
* 🔁 Automatic service restart if down
* 🧾 Logging of actions (`/tmp/self_heal.log`)
* 🔄 Supports multiple services using loops
* 🧠 Conditional execution using Ansible logic

---

## 📂 Project Structure

```
self-healing-project/
│
├── inventory
├── self_heal.yml
└── README.md
```

---

## 🚀 How It Works

1. Ansible checks service status on all nodes
2. If a service is not running:

   * It automatically restarts the service
3. Logs the result for each node

---

## ▶️ Usage

Run the playbook:

```
ansible-playbook -i inventory self_heal.yml \
--private-key=ansible-key.pem -u ubuntu
```

---

## 🧪 Testing the Self-Healing

1. SSH into a node:

```
ssh -i ansible-key.pem ubuntu@<node-ip>
```

2. Stop nginx:

```
sudo systemctl stop nginx
```

3. Run playbook again → it will auto-recover

---

## 🧠 Key Concepts Used

* Ansible loops
* Conditional execution (`when`)
* Register variables
* Idempotent automation
* Service management

---

## 🔥 Real-World Relevance

This project simulates:

* Auto-remediation systems
* Basic monitoring workflows
* Incident response automation

---

## 🚀 Future Enhancements

* Add email/Slack alerts
* Schedule via cron
* Monitor multiple services (nginx, docker, ssh)
* Integrate with Prometheus/Grafana

---

## 💼 Resume Highlight

> Built a self-healing infrastructure automation system using Ansible to detect and automatically recover failed services across multiple EC2 instances.

---

## 👨‍💻 Author

Abhishek Rathore

