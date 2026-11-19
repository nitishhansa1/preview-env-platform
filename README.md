# 🚀 Ephemeral Preview Environment Platform (`preview-env-platform`)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.31%2B-326CE5.svg?logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![GitOps](https://img.shields.io/badge/GitOps-Argo%20CD%20v3.5-EF6B48.svg?logo=argo&logoColor=white)](https://argo-cd.readthedocs.io/)
[![Helm 3](https://img.shields.io/badge/Packaging-Helm%203-0F1689.svg?logo=helm&logoColor=white)](https://helm.sh/)
[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688.svg?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/Frontend-React%2018%20%2B%20Vite-61DAFB.svg?logo=react&logoColor=black)](https://react.dev/)
[![Docker](https://img.shields.io/badge/Containers-Docker%20Buildx-2496ED.svg?logo=docker&logoColor=white)](https://www.docker.com/)
[![Security: Trivy](https://img.shields.io/badge/Security-Trivy%20Scanned-1904DA.svg?logo=aquasec&logoColor=white)](https://trivy.dev/)

> **Production-grade GitOps platform that automatically provisions isolated, full-stack, ephemeral preview environments on Kubernetes for every GitHub Pull Request, complete with dedicated databases, wildcard ingress routing, and automated zero-leak teardown.**

---

## 📑 Table of Contents

- [The Engineering Problem](#-the-engineering-problem)
- [How It Works (The Lifecycle)](#-how-it-works-the-lifecycle)
- [Architecture & Data Flow](#-architecture--data-flow)
- [Live Demo & Visual Proof](#-live-demo--visual-proof)
- [Key Architectural Innovations](#-key-architectural-innovations)
- [Production Hardening & Security](#-production-hardening--security)
- [Real-World Engineering Post-Mortems](#-real-world-engineering-post-mortems)
- [Repository Structure](#-repository-structure)
- [Local Quickstart Guide](#-local-quickstart-guide)
- [Developer Workflow (Making Live Changes)](#-developer-workflow-making-live-changes)
- [Documentation & Deep Dives](#-documentation--deep-dives)
- [License](#-license)

---

## 🎯 The Engineering Problem

In traditional agile engineering teams, pull request reviews suffer from the classic **"Staging Queue"** bottleneck:

| The Traditional Bottleneck | Ephemeral Previews (`preview-env-platform`) |
| :--- | :--- |
| **Shared Staging Contention**: Multiple devs clash over a single shared cluster. Breaking changes in one PR break testing for all other teams. | **Total Namespace Isolation**: Every PR gets its own dedicated Kubernetes namespace (`pr-<number>`) with zero cross-talk. |
| **Untested Infrastructure & Schema Migrations**: PRs are tested against shared databases or mock datasets, leading to production migration failures. | **Dedicated StatefulSets**: Each PR environment runs an isolated PostgreSQL 16 StatefulSet with dynamic PVCs for realistic DB testing. |
| **Reviewer Fatigue**: Product managers, designers, and QA testers must pull code branches, install local dependencies, and compile apps locally. | **Zero-Install URLs**: Every PR generates a live, shareable URL (`http://pr-<num>.127-0-0-1.nip.io`) with frontend, API, and DB ready. |
| **Cloud Waste & Orphaned Resources**: Forgotten staging branches and test clusters rack up monthly infrastructure bills. | **Automatic Cascading Teardown**: Closing or merging the PR triggers Argo CD cascading deletion, instantly reclaiming all compute and storage. |

---

## ⚡ How It Works (The Lifecycle)

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer
    participant GH as GitHub (Repo & Actions)
    participant GHCR as GitHub Container Registry
    participant Argo as Argo CD (ApplicationSet)
    participant K8s as Kubernetes Cluster
    participant Ingress as NGINX Ingress + DNS
    actor Reviewer as Reviewer / QA

    Dev->>GH: Open / Update PR (labeled 'preview')
    activate GH
    GH->>GH: Run CI (Lint, Pytest, Trivy CVE Scan)
    GH->>GHCR: Buildx Build & Push Docker Images (tag: pr-<num>)
    deactivate GH

    Note over Argo,GH: SCM Polling / Webhook detects PR
    activate Argo
    Argo->>K8s: Provision Namespace `pr-<num>`
    Argo->>K8s: Render Helm Chart & Deploy (Frontend, API, Postgres)
    deactivate Argo

    K8s->>Ingress: Expose via http://pr-<num>.127-0-0-1.nip.io
    Reviewer->>Ingress: Interacts with full application live in browser
    
    Dev->>GH: Merge or Close PR
    GH->>Argo: PR Closed Event
    Argo->>K8s: Cascading Teardown: Namespace, Pods, PVCs, Ingress Deleted
```

1. **Pull Request Trigger**: A developer opens or pushes commits to a Pull Request labeled `preview`.
2. **Automated CI**: GitHub Actions runs code quality linters, test suites, and Trivy security scans, building container images with multi-stage caching and publishing to GHCR tagged with `pr-<number>`.
3. **GitOps SCM Discovery**: Argo CD's **ApplicationSet Controller** detects the PR via GitHub API polling and dynamically generates an `Application` CRD (`preview-pr-<number>`).
4. **Namespace Provisioning**: Argo CD applies parameterized Helm templates, provisioning a dedicated namespace (`pr-<number>`) containing the React SPA, FastAPI backend, and PostgreSQL 16 StatefulSet.
5. **Dynamic Routing**: NGINX Ingress Controller automatically configures routing rules using wildcard DNS (`http://pr-<number>.127-0-0-1.nip.io` and RFC 6761 `http://pr-<number>.localho.st`).
6. **Zero-Leak Teardown**: Upon merging or closing the PR, Argo CD's cascading deletion finalizer cleanly wipes the namespace, pods, services, and PersistentVolumeClaims (PVCs).

---

## 🏗️ Architecture & Data Flow

```
                                  +---------------------------------------+
                                  |            GitHub Repository          |
                                  |   (PR Opened / Updated / Closed)      |
                                  +---------------------------------------+
                                       |                             |
                       1. PR Trigger   |                             | 2. SCM Generator
                                       v                             |    Polling (30s)
                    +-----------------------------+                  v
                    |    GitHub Actions CI        |       +---------------------+
                    | - Lint & Pytest / Unit Test |       |   Argo CD Server    |
                    | - Trivy Security Scan       |       |  (ApplicationSet    |
                    | - Build & Push Docker Image |       |   PR Generator)     |
                    |   to GHCR (tag: pr-<num>)   |       +---------------------+
                    +-----------------------------+                  |
                                       |                             | 3. Render Helm Chart &
                                       v                             |    Sync Manifests
                    +-----------------------------+                  v
                    | GitHub Container Registry   |       +----------------------------+
                    | (GHCR: ghcr.io/nitishhansa1)|       | Kubernetes Cluster         |
                    +-----------------------------+       | (KinD / K3s / Cloud K8s)   |
                                                               |
                                                               +---> [ Namespace: pr-<num> ]
                                                                      |-- NGINX Ingress (pr-<num>.127-0-0-1.nip.io)
                                                                      |-- React SPA Frontend (Port 8080)
                                                                      |-- FastAPI Backend (Port 8000)
                                                                      |-- Dedicated Postgres 16 (1Gi PVC)
                                                                      |-- ResourceQuota & Security Contexts
```

### Component Breakdown

| Layer | Technology | Function |
| :--- | :--- | :--- |
| **Cluster Runtime** | Kubernetes (KinD v1.31+ / K3s) | Container orchestration with mapped host ports (80/443) |
| **GitOps Engine** | Argo CD v3.5.6 + ApplicationSet | SCM Pull Request generator with automated sync and pruning |
| **Package Management** | Helm 3 | Parameterized multi-tier application chart (`charts/preview-app`) |
| **Backend API** | FastAPI (Python 3.12) + SQLAlchemy | Job Application Tracker REST API with healthz/readyz probes |
| **Web Frontend** | React 18 + Vite + NGINX Unprivileged | Responsive Single-Page Application (SPA) dashboard |
| **Persistence** | PostgreSQL 16 (StatefulSet) | Isolated per-environment relational database with dedicated PVC |
| **Traffic & DNS** | NGINX Ingress Controller + `nip.io` | Zero-configuration wildcard domain routing without external DNS |
| **CI / Scanning** | GitHub Actions + Aqua Trivy | Automated linting, testing, and container vulnerability scanning |

---

## 📸 Live Demo & Visual Proof

### 1. Active Ephemeral Preview Dashboard
*Reviewers open the dynamic URL (`http://pr-29.127-0-0-1.nip.io`) to test the running application with isolated database records and live PR metadata:*
![Preview Environment Healthy Dashboard](docs/images/preview_environment_healthy.png)

### 2. Argo CD GitOps Synchronization
*Argo CD dynamically discovers the PR, renders the Helm chart, and maintains all Kubernetes resources in a clean `Synced` and `Healthy` state:*
![Argo CD Synced and Healthy](docs/images/argocd_synced_healthy.png)

### 3. Incremental Multi-Stage Docker Builds
*Docker Buildx optimizes build performance with layer caching, compiling unprivileged frontend and backend images:*
![Docker Desktop Builds History](docs/images/docker_desktop_builds.png)

### 4. Declarative ApplicationSet Controller
*The declarative ApplicationSet manifest running in VS Code, configuring GitHub pull request generators and dynamic templating:*
![VS Code ApplicationSet Manifest](docs/images/vscode_applicationset_config.png)

---

## 💡 Key Architectural Innovations

### 1. StatefulSet `volumeClaimTemplates` Immutability Protection
Kubernetes marks `spec.volumeClaimTemplates` inside a StatefulSet as permanently immutable. Injecting commit-specific labels (like `git-sha` or timestamps) into PVC templates causes Argo CD sync failures on every subsequent commit (`Forbidden: updates to statefulset spec are forbidden`).
- **Solution**: Decoupled dynamic metadata. Mutable commit labels are strictly confined to Deployment/Pod annotations, while the StatefulSet PVC template uses only invariant, immutable metadata.

### 2. Deterministic Hashing for Offline Helm Rendering
Argo CD renders Helm templates offline using `helm template` without live API server access. Functions like `lookup` return empty data, causing functions like `randAlphaNum` to regenerate new database passwords on **every reconciliation cycle**, breaking database connectivity.
- **Solution**: Engineered deterministic cryptographic secret hashing:
  ```yaml
  password: {{ printf "%s-%s" .Values.prNumber .Values.postgres.passwordSalt | sha256sum | trunc 24 | b64enc }}
  ```
  This guarantees secret idempotency across unlimited Argo CD sync cycles while keeping passwords unique per preview environment.

### 3. Collision-Free Subdomain DNS Routing (`nip.io` Quirk Fix)
Standard `nip.io` parsing extracts the first four dot-separated integer octets. In `pr-29.127.0.0.1.nip.io`, `nip.io` parsed `29.127.0.0` as the target IP (a public DoD range) rather than `127.0.0.1`, causing connection timeouts.
- **Solution**: Standardized on dashed IP notation `pr-<num>.127-0-0-1.nip.io` and added dual-rule support for RFC 6761 `pr-<num>.localho.st`, guaranteeing instantaneous local resolution across all operating systems.

### 4. Database Connection Resilience (Startup Race Condition Budget)
When a fresh PVC is provisioned, PostgreSQL's `initdb` scripts format the filesystem and configure tables. If the backend API times out too quickly, it enters a crash loop.
- **Solution**: Implemented an exponential retry budget in `app/backend/app/main.py` allowing up to 60 seconds (15 retries × 4s backoff) for PostgreSQL to accept connections and complete auto-migrations.

---

## 🛡️ Production Hardening & Security

Every preview environment is deployed with defense-in-depth security best practices:

- 👤 **Non-Root Execution**: Backend runs as dedicated UID `10001` (`appuser`); Frontend runs under NGINX unprivileged UID `101`.
- 🔒 **Read-Only Root Filesystems**: Both frontend and backend pods enforce `readOnlyRootFilesystem: true`. Writable runtime directories (`/tmp`, `/var/cache`) are mounted as isolated in-memory `emptyDir` volumes.
- 🚫 **Linux Capability Dropping**: All default kernel capabilities are dropped (`capabilities.drop: [ALL]`) to prevent container breakout exploits.
- 📦 **Resource Boundaries (Noisy Neighbor Protection)**: Strict per-namespace `ResourceQuota` caps prevent memory leaks or denial-of-service from exhausting the host cluster:
  ```yaml
  hard:
    requests.cpu: "300m"
    requests.memory: "256Mi"
    limits.cpu: "800m"
    limits.memory: "768Mi"
    pods: "5"
  ```
- 🔍 **Trivy Vulnerability Scanning**: GitHub Actions blocks image publishing if critical CVEs are detected in base OS packages or application dependencies.

---

## 🛠️ Real-World Engineering Post-Mortems

Here is a summary of real engineering hurdles encountered and resolved during the development of this platform (detailed deep dives available in [`docs/problems-and-fixes.md`](docs/problems-and-fixes.md)):

| # | Incident / Issue | Root Cause | Engineering Fix |
|---|------------------|------------|-----------------|
| **01** | **Argo CD Sync Failure (`volumeClaimTemplates` immutable)** | Dynamic git SHA labels placed inside StatefulSet PVC templates violated Kubernetes API immutability rules. | Isolated mutable labels from PVC metadata; bound only stable invariant labels. |
| **02** | **HTTP 500: `relation "applications" does not exist`** | Fast-starting FastAPI pod exhausted its 10-second DB connection retry window before fresh PostgreSQL PVC finished `initdb`. | Expanded DB retry budget to 60s (15 × 4s) to tolerate disk formatting latency. |
| **03** | **ApplicationSet Helm Values Path Mismatch** | ApplicationSet passed nested parameters (`global.prNumber`) that did not match flat top-level keys in `values.yaml`. | Aligned `argocd/applicationset.yaml` to pass flat keys matching `values.yaml`. |
| **04** | **`nip.io` DNS Parsing Collision** | Subdomain format `pr-29.127.0.0.1.nip.io` collided with octet parsing, routing traffic to DoD public IP `29.127.0.0.1`. | Migrated to dashed notation `pr-<num>.127-0-0-1.nip.io` and RFC 6761 `localho.st`. |
| **05** | **Offline Helm Rendering Password Mutation** | Offline `helm template` cannot read cluster state; `randAlphaNum` regenerated DB passwords on every sync. | Replaced with deterministic SHA-256 cryptographic salt: `printf "%s-%s" PR salt \| sha256sum`. |
| **06** | **IPv6 vs IPv4 Healthcheck Probe Failure** | Alpine container resolved `localhost` to `::1` while NGINX listened on IPv4 `127.0.0.1`. | Explicitly configured healthchecks and probes to bind and query `127.0.0.1`. |
| **07** | **Noisy Neighbor Resource Contention** | Multiple concurrent preview environments exhausted local host memory. | Enforced strict per-namespace `ResourceQuota` limiting each preview to 800m CPU / 768Mi RAM. |

---

## 📂 Repository Structure

```
preview-env-platform/
├── .github/
│   └── workflows/
│       ├── ci.yaml                   # CI: Linting, Pytest, Trivy scans, Docker Buildx push
│       └── pr-comment.yaml           # Automated PR bot commenting live preview URLs
├── app/
│   ├── backend/                      # FastAPI Python backend application
│   │   ├── app/                      # Main application logic, models, schemas, database
│   │   ├── tests/                    # Pytest test suite
│   │   ├── Dockerfile                # Multi-stage non-root Python container
│   │   └── requirements.txt          # Pinned backend dependencies
│   └── frontend/                     # React 18 + Vite frontend application
│       ├── src/                      # UI components, API client, Tailwind styles
│       ├── nginx.conf                # Hardened unprivileged NGINX configuration
│       ├── Dockerfile                # Multi-stage build with NGINX runtime
│       └── package.json              # Frontend dependencies and build scripts
├── argocd/
│   └── applicationset.yaml           # Declarative Pull Request GitOps SCM generator
├── charts/
│   └── preview-app/                  # Parameterized Helm 3 application chart
│       ├── templates/                # Deployments, StatefulSet, Ingress, Quota, Services
│       ├── Chart.yaml                # Helm chart metadata
│       └── values.yaml               # Default parameters and resource definitions
├── docs/
│   ├── images/                       # Screenshots of running environments and pipelines
│   ├── PROJECT_DOCUMENTATION.md      # Full engineering handbook & operational runbook
│   └── problems-and-fixes.md         # Detailed post-mortems of real production bugs
├── scripts/
│   ├── setup-kind.sh                 # 1-command bootstrap: Kind + NGINX Ingress + Argo CD
│   └── smoke-test.sh                 # Automated endpoint and ingress health verification
├── docker-compose.yml                # Local developer alternative for offline testing
└── LICENSE                           # MIT License
```

---

## 🚀 Local Quickstart Guide

### Prerequisites
- [Docker Desktop](https://docs.docker.com/get-docker/) (v24.0+)
- [kubectl](https://kubernetes.io/docs/tasks/tools/) (v1.28+)
- [kind](https://kind.sigs.k8s.io/) (v0.20+)
- [Helm](https://helm.sh/docs/intro/install/) (v3.12+)

### Step 1: Clone the Repository
```bash
git clone https://github.com/nitishhansa1/preview-env-platform.git
cd preview-env-platform
```

### Step 2: Bootstrap KinD Cluster, Ingress, & Argo CD
Run the automated bootstrap script to spin up the local Kubernetes cluster with port mappings (80/443), NGINX Ingress, and Argo CD:
```bash
chmod +x scripts/setup-kind.sh
./scripts/setup-kind.sh
```

### Step 3: Configure GitHub Token for ApplicationSet Polling
To allow Argo CD to watch GitHub Pull Requests without encountering API rate limits (60 req/hr):
```bash
kubectl create secret generic github-pr-token \
  -n argocd \
  --from-literal=token="<YOUR_GITHUB_PERSONAL_ACCESS_TOKEN>"
```

### Step 4: Apply the GitOps ApplicationSet
```bash
kubectl apply -f argocd/applicationset.yaml
```

### Step 5: Access Argo CD UI
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```
- **URL**: `https://localhost:8080`
- **Username**: `admin`
- **Password**: Retrieve with:
  ```bash
  kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
  ```

### Step 6: Access Preview Environments
Any active PR is immediately accessible in your browser at:
`http://pr-<number>.127-0-0-1.nip.io` (or `http://pr-<number>.localho.st`)

To run an automated health and smoke test:
```bash
./scripts/smoke-test.sh <pr-number>
```

---

## 🔄 Developer Workflow (Making Live Changes)

To push an update to an existing PR and observe the automated preview lifecycle:

```bash
# 1. Edit frontend or backend code
cd preview-env-platform

# 2. Commit and push to your PR branch
git add .
git commit -m "feat(ui): add real-time pipeline status banner"
git push origin <your-pr-branch>
```

1. **GitHub Actions** triggers: builds, scans with Trivy, and pushes container image `ghcr.io/nitishhansa1/preview-env-platform-frontend:pr-<number>`.
2. **Argo CD** detects the new Git commit SHA (`head_sha`) within 30 seconds and triggers an automated rolling update.
3. Refresh `http://pr-<number>.127-0-0-1.nip.io` in your browser (`Ctrl + F5`) to see your changes live!
4. **Merge or Close the PR**: Argo CD immediately detects closure and triggers cascading garbage collection, deleting the namespace and freeing all cluster resources.

---

## 📚 Documentation & Deep Dives

For comprehensive guides, incident post-mortems, and runbooks:
- 📖 [**Engineering & Runbook Guide** (`docs/PROJECT_DOCUMENTATION.md`)](docs/PROJECT_DOCUMENTATION.md) — Comprehensive technical overview, architectural decisions, and operational runbook.
- 🛠️ [**Troubleshooting & Post-Mortem Log** (`docs/problems-and-fixes.md`)](docs/problems-and-fixes.md) — In-depth post-mortem documentation for 7+ real-world production incidents.
- 🤝 [**Contributing Guide** (`CONTRIBUTING.md`)](CONTRIBUTING.md) — Guidelines for code style, branch management, and submitting PRs.

---

## 📄 License

This project is open-source and licensed under the [MIT License](LICENSE).
