# DevOps Assignment #01

* **Student Register Number:** URK24CS1090
* **Course:** DevOps (B.Tech Computer Science and Engineering)
* **Assignment Type:** Scenario-Based / Application-Oriented
* **Submission Date:** 11.12.2026

---

## Scenario 1: Version Control Using Git

### Problem Statement
A team of five developers is working on the same project, and one developer accidentally overwrites another developer's code. Explain how Git branching, merging, and version control can prevent this problem.

### Solution
Git prevents accidental code overwrites and enables safe parallel collaboration through **distributed version control, isolated branching, controlled merging, and repository protection rules**.

* **Distributed Version Control & History:** Every developer clones the full repository with complete commit history. Every change is tracked via a unique SHA-1 hash, allowing teams to inspect logs (`git log`) and safely undo mistakes (`git revert`).
* **Isolated Feature Branching:** Developers create separate branches for each task (`git checkout -b feature/name`) rather than working directly on `main`, preventing interference.
* **Safe Merging & Conflict Detection:** Pull Requests enforce peer review before merging. If two developers edit the same lines, Git blocks the merge and flags a **merge conflict** for manual resolution instead of overwriting code.
* **Branch Protection Rules:** Locking the `main` branch prevents force pushes (`git push --force`) and mandates passing checks before integration.

---

## Scenario 2: Online Shopping Application (CI/CD & Automation)

### Problem Statement
An e-commerce company frequently releases new features. However, manual testing and deployment take several days. How can DevOps practices help automate the software development and deployment process?

### Solution
To reduce release cycles from days to minutes, the company should implement an automated **CI/CD pipeline** supported by **containerization, Infrastructure as Code (IaC), and continuous monitoring**.

```text
[Developer Push] ──▶ [CI: Build & Tests] ──▶ [Docker Image] ──▶ [CD: Kubernetes] ──▶ [Monitoring]
```

* **Continuous Integration (CI):** Tools like **GitHub Actions** or **Jenkins** automatically build the application and run unit, integration, and security tests on every commit.
* **Containerization (Docker):** Packaging microservices into **Docker containers** guarantees consistent environments across development, testing, and production.
* **Continuous Deployment (CD):** **Kubernetes** automates zero-downtime rolling or blue-green deployments and enables instant rollbacks if errors occur.
* **IaC & Monitoring:** **Terraform/Ansible** provision cloud infrastructure automatically, while **Prometheus and Grafana** monitor checkout latency and system health in real time.
