---
name: 💡 Propose a New Lab Scenario
about: Suggest a real-world troubleshooting outage, security challenge, or YAML reference.
title: "[LAB] <CKA|CKS|Other> - <Domain>: short title" # Example : "[LAB] CKA - Services & Networking: HTTPRoute returns 404 after Gateway migration"
labels: enhancement

---

## 1. Proposal Type
*What kind of contribution are you proposing?*
- [ ] 🚨 **Real-world Troubleshooting Outage** (broken cluster, failing workload, DNS/storage/network failure)
- [ ] 🛠️ **Real-world Build, Installation & Configuration Scenario** (cluster bootstrap, upgrade, HA setup, OS prep)
- [ ] 🔐 **Security Challenge** (hardening, RBAC, supply chain, runtime threat detection)
- [ ] 📄 **YAML Reference / Cheat Sheet** (clean, copy-paste-ready manifest template)

## 2. Target Certification Track
- [ ] **CKA** (Certified Kubernetes Administrator)
- [ ] **CKS** (Certified Kubernetes Security Specialist)
- [ ] **Future Track** (CKAD / Openshift/ Terraform / GitOps)
## 3. Scenario Summary
Describe the broken state, outage, security flaw, or YAML pattern the learner needs to work through.

## 4. Proposed Verification Step
How should the learner verify they successfully solved the lab? # Example: kubectl get pods -n demo shows Running (1/1)
```bash
```
## 5. Target Domain & Subject (Check all that apply)

### CKA Domains (Kubernetes v1.37 Syllabus)
- [ ] **Troubleshooting (30%)**
  - Cluster & node failures (`NotReady`, `kubelet`, certificates, CRI)
  - Control plane component failures (API server, scheduler, controller-manager, `etcd`)
  - Application debugging (`Pending`, `CrashLoopBackOff`, `ImagePullBackOff`, exit codes)
  - Resource monitoring & container output streams (`kubectl top`, Metrics Server, logs)
  - Service, CoreDNS & network connectivity debugging
- [ ] **Cluster Architecture, Installation & Configuration (25%)**
  - Prepare underlying infrastructure for installing a Kubernetes cluster (OS prerequisites, container runtime, sysctl/kernel parameters, swap)
  - RBAC (`Role`, `ClusterRole`, `RoleBinding`, `ServiceAccount`)
  - `kubeadm` cluster setup, upgrades & lifecycle management
  - Highly available control plane & `etcd` backup/restore
  - Helm & Kustomize for cluster components
  - Extension interfaces (`CNI`, `CSI`, `CRI`), CRDs & Operators
- [ ] **Services & Networking (20%)**
  - Pod-to-Pod connectivity & NetworkPolicies (allow/deny/egress)
  - Services (`ClusterIP`, `NodePort`, `LoadBalancer`) & Endpoints
  - **Gateway API** (`GatewayClass`, `Gateway`, `HTTPRoute`)
  - Ingress controllers & Ingress resources
  - CoreDNS & service discovery
- [ ] **Workloads & Scheduling (15%)**
  - Deployments, rolling updates & rollbacks
  - ConfigMaps & Secrets (env vars & volumes)
  - Workload autoscaling (HPA) & self-healing (liveness/readiness probes)
  - Pod admission and scheduling (`requests`/`limits`, `nodeSelector`, `nodeAffinity`, taints/tolerations, `PodDisruptionBudget`, `LimitRange`, `ResourceQuota`)
- [ ] **Storage (10%)**
  - StorageClasses & dynamic provisioning
  - PersistentVolumes (PV), PersistentVolumeClaims (PVC) & binding modes
  - Volume types, access modes & reclaim policies

### CKS Domains (Kubernetes v1.37 Syllabus)
- [ ] **Minimize Microservice Vulnerabilities (20%)**
  - Pod Security Standards (`restricted` / `baseline`), SecurityContexts
  - Kubernetes Secrets management & encryption at rest
  - Isolation techniques (multi-tenancy, sandboxed containers)
  - Pod-to-Pod encryption (Cilium, Istio / mTLS)
- [ ] **Supply Chain Security (20%)**
  - Minimal base images, SBOMs, CI/CD & artifact repositories
  - Permitted registries, image signing & validation (`cosign`, `trivy`)
  - Static manifest analysis & admission policies
- [ ] **Monitoring, Logging & Runtime Security (20%)**
  - Threat detection across infrastructure, apps & networks (e.g., Falco)
  - Attack phase investigation & container immutability at runtime
  - Kubernetes Audit Logs configuration & analysis
- [ ] **Cluster Setup (15%)**
  - CIS Benchmarks (`kube-bench`) for `etcd`, `kubelet`, `kubedns`, `kube-apiserver`
  - Ingress with TLS
  - Protecting node metadata & endpoints
  - Verifying platform binaries before deploying
- [ ] **Cluster Hardening (15%)**
  - ServiceAccount hardening (disabling default tokens, least privilege)
  - Restricting access to the Kubernetes API
  - Upgrading Kubernetes to mitigate vulnerabilities
- [ ] **System Hardening (10%)**
  - Least-privilege IAM & minimizing host OS footprint
  - Minimizing external network access
  - Kernel hardening tools (`AppArmor`, `seccomp`)

## 6. Categorization Questions
*Help us classify and prioritize this scenario quickly:*
1. **Difficulty level:**
   - [ ] Beginner (Fundamentals)
   - [ ] Intermediate (Exam-level, ~5–10 min task)
   - [ ] Advanced (Multi-component production outage, 15+ min)
2. **Estimated time to solve:** <!-- e.g., 5 mins / 10 mins / 20 mins -->
3. **Prerequisites / Tools needed beyond `kind` + `kubectl`:** <!-- e.g., None / Helm / kube-bench / Falco / Gateway API CRDs / trivy -->
4. **Is this reproducible in a local 3-node `kind` cluster?**
   - [ ] Yes
   - [ ] No (requires VM / `kubeadm` / extra node setup) — *please explain below*

