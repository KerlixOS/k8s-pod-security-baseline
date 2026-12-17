<p align="center">
  <img src="./podsecurity.jpg" alt="Kubernetes Pod Security Baseline" width="100%" />
</p>

# Kubernetes Pod Security Baseline

A minimal, production-ready Kubernetes Deployment manifest aligned with the **Restricted** Pod Security Standard (PSS), applying 5 essential security controls out of the box.

## Included Controls
- `runAsNonRoot: true` & `runAsUser: 10001` — Blocks root container execution and enforces an explicit non-root UID/GID.
- `readOnlyRootFilesystem: true` — Locks the container root filesystem against runtime tampering, using ephemeral `emptyDir` mounts only for required writable paths (`/tmp`, `/var/cache/nginx`, `/var/run`).
- `capabilities.drop: ["ALL"]` — Strips all default Linux kernel capabilities to minimize the attack surface.
- `allowPrivilegeEscalation: false` — Prevents child processes from gaining more privileges than the parent process.
- `seccompProfile.type: RuntimeDefault` — Restricts available system calls using the container runtime's default seccomp profile.
- `automountServiceAccountToken: false` & Resource Limits — Prevents unnecessary API token exposure and mitigates resource exhaustion.

## Usage
Apply the manifest to a test or staging cluster:
```bash
kubectl apply -f pod-security-baseline.yaml
kubectl get pods -l app=hardened-app
```
