# GitOps-Based Deployment
By Abdul Hameed Ansari Mohammed — Site Reliability Engineer | Cloud DevOps Engineer, Atlanta, GA.
## Stack
Argo CD, Kubernetes, Git
## How it flows
Git Push -> Argo CD -> Sync -> Cluster. Rollback = git revert.
## Run / validate
```bash
kubectl apply --dry-run=client -f argocd/application.yaml
```
## Notes
Production patterns: least-privilege IAM, pinned versions, health checks, rollback by reverting Git.
