1. Container Image Layer

Base image security → Use trusted minimal base images, keep them patched.

Dependencies (SCA) → Scan for vulnerable libraries/packages.

Build process → Multi-stage builds, avoid secrets in images, non-root users.

Signing & Integrity → Cosign/Notary for image signing & verification.

2. Container Runtime Layer

Process isolation → Drop unnecessary capabilities, run as non-root.

Filesystem protection → Read-only root FS, limit mounts.

Networking controls → Restrict container-to-container traffic.

Runtime monitoring → Detect abnormal syscalls, privilege escalations (Falco, eBPF).

3. Kubernetes Pod / Workload Layer

Pod security → Use Pod Security Standards (PSS) or OPA/Gatekeeper.

Secrets management → Store secrets in vaults, not in plain manifests.

Resource controls → Limit CPU/memory to prevent DoS.

Network policies → Restrict pod-to-pod/namespace communication.

4. Cluster Control Plane Layer

API server → Strong RBAC, disable anonymous access, audit logs.

etcd → Encrypt data at rest, lock down access.

Kubelet security → TLS, limit permissions.

Admission controllers → Enforce security policies (e.g., no privileged pods).

5. Node / Host Layer

Host OS hardening → Patch kernel, CIS benchmarks.

Minimal attack surface → Disable unused services, restrict SSH.

Container runtime isolation → Use gVisor/Kata Containers for stronger boundaries if needed.

Logging/monitoring → Node-level intrusion detection (e.g., Wazuh, OSSEC).

6. CI/CD Supply Chain Layer

Code pipeline security → Protect CI/CD credentials, GitHub/GitLab Actions review.

Artifact integrity → Verify image signatures before deploying.

IaC scanning → Terraform/Kubernetes manifest scanning (Checkov, tfsec).

Test gating → Prevent deploy if vulnerabilities are detected.

7. Cloud / Infrastructure Layer

Cloud IAM → Least privilege for roles, rotate keys (STS).

Networking → Secure VPC, NACLs, Security Groups, service mesh if needed.

Storage → Encrypt persistent volumes and object stores.

Monitoring & Detection → Cloud-native tools (CloudTrail, GuardDuty) integrated with k8s.


<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/f2370324-209b-4c19-84e6-9bd1e1dd6420" />

<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/592387d7-6103-4eca-9315-5f2ef6e885a0" />


