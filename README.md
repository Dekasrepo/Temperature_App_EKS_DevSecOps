# Temperature Converter: CI/CD Deployment to Amazon EKS

A small Flask temperature-conversion application deployed to Amazon EKS. GitHub Actions runs Python checks, builds a container image, scans it with Trivy, pushes the image to Amazon ECR, and applies the Kubernetes resources.

AWS authentication uses GitHub Actions OIDC. No long-lived AWS access keys are stored in the repository.

## Architecture

```mermaid
flowchart LR
  A[Pull request or push to main] --> B[GitHub Actions]
  B --> C[Python CI: lint, tests, Bandit, pip-audit]
  C -->|push to main only| D[Build container]
  D --> E[Trivy image scan]
  E -->|scan passes| F[Push immutable SHA tag to ECR]
  F --> G[GitHub OIDC and AWS STS]
  G --> H[Apply manifests to EKS]
  H --> I[Deployment pods]
  J[AWS Load Balancer Controller] --> K[Application Load Balancer]
  K --> I
```

Pull requests run the Python CI checks only. Image build, image scanning, ECR push and EKS deployment run only after a successful push to `main`.

## Application endpoints

| Path | Purpose |
|---|---|
| `/` | Browser UI for Celsius, Fahrenheit and Kelvin conversion |
| `/api/convert?value=100&from=celsius&to=fahrenheit` | JSON API |
| `/convert?celsius=25` | Legacy conversion endpoint |
| `/health` | Health check used by Kubernetes probes |

Invalid values, unsupported units and temperatures below absolute zero return HTTP 400.

## Repository structure

```text
.
├── .dockerignore
├── .github/workflows/eks.yaml
├── K8/
│   ├── deployment.yaml
│   ├── ingress.yaml
│   └── service.yaml
├── app.py
├── cluster.yaml
├── Dockerfile
├── iam_policy.json
├── requirements.txt
└── test_app.py
```

## CI checks

The CI job runs for pull requests and pushes to `main`:

- **Flake8:** lint and common Python errors.
- **Pytest:** application and conversion tests.
- **Bandit:** static analysis of the Flask application.
- **pip-audit:** checks pinned Python dependencies for known vulnerabilities.

Run them locally:

```bash
python -m pip install -r requirements.txt
python -m pip install flake8 pytest bandit pip-audit
flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
flake8 . --count --max-complexity=10 --max-line-length=127 --statistics
pytest
bandit -r app.py -lll
pip-audit -r requirements.txt
```

## Container build and security

The Docker image:

- Uses the slim Python 3.12 base image.
- Installs only the pinned application dependencies.
- Runs Gunicorn as a non-root user (UID 10001).
- Excludes Git metadata, CI files, local credentials, tests and infrastructure files through `.dockerignore`.
- Writes application logs to stdout/stderr.

Trivy scans the built image before it is pushed to ECR. The pipeline fails on fixable HIGH or CRITICAL vulnerabilities. ECR image tags use the full Git commit SHA rather than `latest`, so each deployment refers to a specific build.

## Kubernetes hardening

The Deployment manifest includes:

- Non-root pod and container execution.
- RuntimeDefault seccomp profile.
- Dropped Linux capabilities and disabled privilege escalation.
- Read-only container root filesystem, with a small in-memory `/tmp` mount for runtime temporary files.
- Startup, readiness and liveness probes using `/health`.
- CPU and memory requests/limits.
- Rolling updates with zero unavailable replicas during a normal rollout.

The manifest expects the `IMAGE_URI` environment variable to contain the complete ECR image URI. The GitHub Actions workflow passes the exact image URI produced by the build job into the manifest before applying it.

## AWS and EKS setup

This repository's deployment workflow expects the following resources to exist already:

1. An ECR repository named `temp-converter-api` in `eu-west-3`.
2. An EKS cluster named `my-eks-cluster` in `eu-west-3`.
3. A namespace named `temp-app`.
4. A GitHub OIDC provider and two IAM roles:
   - `temperature_app_ecr` for ECR authentication and image push.
   - `temperature_app_eks` for EKS access and Kubernetes deployment.
5. An AWS Load Balancer Controller installed in the cluster, with its own IAM role and policy.
6. The pipeline IAM role mapped to the Kubernetes namespace through an EKS access entry and access policy.

The IAM trust policies should restrict the GitHub OIDC subject to this repository and the `main` branch, with `aud` set to `sts.amazonaws.com`.

The role ARNs in the workflow currently refer to the AWS account used when this project was configured. If you fork the repository or use a different AWS account, replace those role ARNs and confirm the region, cluster name and ECR repository before enabling deployment.

### Cluster creation

The supplied `cluster.yaml` uses eksctl to create the cluster and managed node group. Review the Kubernetes version, region, availability zones, instance type and capacity against current EKS support and your AWS budget before creating resources.

```bash
eksctl create cluster -f cluster.yaml
kubectl get nodes
kubectl create namespace temp-app
```

EKS control plane, EC2 nodes, NAT gateways and load balancers incur charges. Delete resources when they are no longer needed.

### AWS Load Balancer Controller

The controller watches Kubernetes Ingress resources and provisions the ALB. The repository includes `iam_policy.json` for the controller role. Install the controller once per cluster using the official AWS Load Balancer Controller instructions and verify that its pods are ready before applying the Ingress.

## Deployment flow

On a push to `main`, the workflow:

1. Runs Python CI checks.
2. Assumes the ECR IAM role through GitHub OIDC.
3. Builds the container and scans it with Trivy.
4. Pushes the scanned image to ECR with the full commit SHA as its tag.
5. Assumes the EKS deployment role through GitHub OIDC.
6. Updates kubeconfig, renders the Deployment manifest with the exact image URI, and applies the Deployment, Service and Ingress.
7. Waits for the Deployment rollout to complete.

The pipeline does not create the EKS cluster, ECR repository, IAM roles, namespace, or AWS Load Balancer Controller. Those are one-time prerequisites.

## Verify the deployment

```bash
kubectl get nodes
kubectl get pods -n temp-app
kubectl get svc -n temp-app
kubectl get ingress -n temp-app
kubectl rollout status deployment/temp-app -n temp-app
```

When the ALB address appears, test the endpoints:

```bash
curl http://<ALB_DNS_NAME>/health
curl "http://<ALB_DNS_NAME>/api/convert?value=100&from=celsius&to=fahrenheit"
```

Open `http://<ALB_DNS_NAME>/` to use the browser interface.

## Troubleshooting

| Symptom | Check |
|---|---|
| Pipeline cannot assume AWS role | Verify the GitHub OIDC provider, audience and repository/branch subject in the IAM trust policy |
| ECR push is denied | Check ECR permissions on the `temperature_app_ecr` role and that the repository exists in the configured region |
| `kubectl` is Unauthorized or Forbidden | Check the EKS access entry, associated access policy and `temp-app` namespace scope |
| Pods fail to start | Inspect `kubectl describe pod` and `kubectl logs`; confirm the image URI exists and the container listens on port 8080 |
| Readiness or liveness probe fails | Check `/health` from inside the pod and inspect application logs |
| Ingress has no ALB address | Check AWS Load Balancer Controller pod status, logs, IAM role and subnet tags |
| Trivy blocks the image | Review the reported package and CVE; update dependencies or the base image rather than suppressing findings without review |

Useful commands:

```bash
kubectl get pods -n temp-app -o wide
kubectl describe deployment temp-app -n temp-app
kubectl logs -n temp-app deployment/temp-app --tail=100
kubectl logs -n kube-system deployment/aws-load-balancer-controller --tail=100
```

## Cleanup

The EKS control plane, nodes, NAT gateways and ALB can incur ongoing costs.

```bash
kubectl delete -f K8/ingress.yaml
helm uninstall aws-load-balancer-controller -n kube-system
eksctl delete cluster -f cluster.yaml
```

Delete the Ingress first and allow the controller to remove the ALB before deleting the cluster. Check for leftover NAT gateways, Elastic IPs, ECR images and other billable resources afterwards.

## Technology stack

AWS EKS · Amazon ECR · Application Load Balancer · IAM · GitHub OIDC · GitHub Actions · Docker · Kubernetes · eksctl · Helm · Python · Flask · Gunicorn · pytest · Bandit · pip-audit · Trivy

## Author

**Jane Obikwelu**  
Cloud and DevOps Engineer | AWS | Kubernetes | CI/CD | DevSecOps
