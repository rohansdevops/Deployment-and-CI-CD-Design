# sync-service — Jenkins CI/CD Pipeline

A Jenkins declarative pipeline for **sync-service** (Spring Boot + MongoDB), deploying to GCP VMs across three environments: **QA**, **Staging**, and **Production**.

---

## Table of Contents

- [How It Works](#how-it-works)
- [Branch → Environment Mapping](#branch--environment-mapping)
- [Pipeline Stages](#pipeline-stages)
- [Jenkins Credentials Setup](#jenkins-credentials-setup)
- [Approval Gates](#approval-gates)
- [Auto-Rollback](#auto-rollback)
- [Pipeline Options](#pipeline-options)
- [Prerequisites](#prerequisites)

---

## How It Works

```
GitHub Push / PR
      │
      ▼
Jenkins (triggered via webhook)
      │
      ├─ Build & Test (all branches)
      │
      ├─ develop  ──────────────────► Deploy → QA          (auto)
      │
      ├─ release  ──► Approve?  ────► Deploy → Staging     (1 approval)
      │
      └─ main     ──► Approve? ×2 ──► Deploy → Production  (2 approvals)
```

Each deploy follows this sequence on the target VM:

```
Backup existing JAR
    → Stop running service
    → Upload new JAR (via SCP)
    → Start new service (nohup)
    → Health check /actuator/health (12 attempts × 10s)
    → Auto-rollback if health checks fail
```

---

## Branch → Environment Mapping

| Branch    | Environment | Approval Required | Auto-Deploy |
|-----------|-------------|-------------------|-------------|
| `develop` | QA          | ❌ None            | ✅ Yes      |
| `release` | Staging     | ✅ 1 approval      | After approval |
| `main`    | Production  | ✅ 2 approvals     | After approvals |
| Any other | —           | —                 | Build & Test only |

---

## Pipeline Stages

### 1. Build & Test
Runs on **every branch** for every push.

- Executes `./mvnw clean package` using the Maven wrapper
- Publishes JUnit test results from `target/surefire-reports/`
- Archives the built JAR as a Jenkins artifact on success

### 2. Deploy → QA
Triggered only on the `develop` branch. No approval needed — deploys automatically after a successful build.

### 3. Approve → Staging
Triggered on the `release` branch. Pauses the pipeline and waits up to **30 minutes** for a `team-lead` or `devops` user to approve in the Jenkins UI before proceeding.

### 4. Deploy → Staging
Runs immediately after staging approval is granted.

### 5. Approve → Production
Triggered on the `main` branch. Requires **two separate approvals**:

- **Approval 1/2** — must be granted by `tech-lead` or `cto`
- **Approval 2/2** — must be granted by `devops-lead` or `cto`

Each approval window is **60 minutes**. If not approved in time, the pipeline aborts automatically.

### 6. Deploy → Production
Runs after both production approvals are granted.

---

## Jenkins Credentials Setup

Go to **Jenkins → Manage Jenkins → Credentials → (Global) → Add Credential** and create the following:

### VM Host Addresses

| Credential ID     | Type        | Description                        |
|-------------------|-------------|------------------------------------|
| `QA_VM_HOST`      | Secret Text | IP or hostname of the QA VM        |
| `STAGING_VM_HOST` | Secret Text | IP or hostname of the Staging VM   |
| `PROD_VM_HOST`    | Secret Text | IP or hostname of the Production VM|

### MongoDB URIs

| Credential ID      | Type        | Description                         |
|--------------------|-------------|-------------------------------------|
| `MONGO_URI_QA`     | Secret Text | MongoDB connection string for QA    |
| `MONGO_URI_STAGING`| Secret Text | MongoDB connection string for Staging|
| `MONGO_URI_PROD`   | Secret Text | MongoDB connection string for Prod  |

### SSH Key

| Credential ID | Type                | Description                               |
|---------------|---------------------|-------------------------------------------|
| `GCP_SSH_KEY` | SSH Username + Key  | Private key used to SSH into the GCP VMs  |

> **Important:** The `ubuntu` user (set via `DEPLOY_USER`) must exist on all VMs and the corresponding public key must be in `~ubuntu/.ssh/authorized_keys`.

---

## Approval Gates

Approvals are done through the **Jenkins UI**:

1. Open the running pipeline build.
2. Click the **paused stage** (e.g., `Approve → Production`).
3. Click **Approve** (or **Abort** to cancel the deployment).

Only users in the specified submitter groups can approve. Attempting to approve from an unauthorised account will be rejected by Jenkins.

| Stage              | Approvers                    | Timeout    |
|--------------------|------------------------------|------------|
| Approve → Staging  | `team-lead`, `devops`        | 30 minutes |
| Approve → Prod 1/2 | `tech-lead`, `cto`           | 60 minutes |
| Approve → Prod 2/2 | `devops-lead`, `cto`         | 60 minutes |

---

## Auto-Rollback

If the health check fails after deployment, the pipeline automatically rolls back to the previous version — no manual intervention needed.

**Health check logic:**

- Polls `http://localhost:8080/actuator/health` every 10 seconds
- Up to **12 attempts** (2 minutes total)
- If all attempts fail:
  1. Kills the new process
  2. Restores the `.bak` JAR (previous version)
  3. Restarts the service with the old JAR
  4. Pipeline exits with failure (build marked red)

> A `.bak` file is only available if a previous deployment had run successfully. First-time deploys have no backup to restore from.

---

## Pipeline Options

The pipeline is configured with these global options:

| Option                    | Value      | Effect                                         |
|---------------------------|------------|------------------------------------------------|
| `disableConcurrentBuilds` | —          | Only one build runs at a time per branch       |
| `timeout`                 | 45 minutes | Entire pipeline aborts if it exceeds this      |
| `buildDiscarder`          | Keep last 10 | Older build logs and artifacts are auto-deleted |

---

## Prerequisites

### On the Jenkins Server
- Jenkins with the following plugins installed:
  - **Pipeline** (declarative pipeline support)
  - **SSH Agent** (`sshagent` step)
  - **Credentials Binding**
  - **JUnit** (test result publishing)
- Java 17+ available on the Jenkins agent
- Maven Wrapper (`mvnw`) present in the repository root

### On Each Target VM (QA / Staging / Prod)
- Ubuntu with Java 17+ installed: `sudo apt install -y openjdk-17-jre`
- User `ubuntu` exists with the Jenkins SSH public key authorised
- Deploy directory exists with correct ownership:
  ```bash
  sudo mkdir -p /opt/sync-service
  sudo chown ubuntu:ubuntu /opt/sync-service
  ```
- Port `8080` open internally (health check runs from localhost, no firewall change needed)
- `curl` installed: `sudo apt install -y curl`

### Spring Boot Application
- `spring-boot-starter-actuator` on the classpath (required for `/actuator/health`)
- Spring profiles configured: `qa`, `staging`, `prod` in `application-{profile}.yml`

---

## Environment Variables (Set by Pipeline)

These are available inside the pipeline automatically — do **not** hardcode them anywhere:

| Variable          | Source                       | Used In         |
|-------------------|------------------------------|-----------------|
| `APP_NAME`        | Hardcoded (`sync-service`)   | Logging context |
| `DEPLOY_DIR`      | Hardcoded (`/opt/sync-service`) | SSH commands |
| `DEPLOY_USER`     | Hardcoded (`ubuntu`)         | SSH login user  |
| `JAR_NAME`        | Hardcoded (`sync-service.jar`) | Deploy & rollback |
| `QA_HOST`         | Jenkins Credential           | QA SSH target   |
| `STAGING_HOST`    | Jenkins Credential           | Staging SSH target |
| `PROD_HOST`       | Jenkins Credential           | Prod SSH target |
| `MONGO_URI_QA`    | Jenkins Credential           | JVM arg at startup |
| `MONGO_URI_STAGING` | Jenkins Credential         | JVM arg at startup |
| `MONGO_URI_PROD`  | Jenkins Credential           | JVM arg at startup |
