# gitops-demo

TP4 DevSecOps : Docker, Trivy, GitHub Actions et ArgoCD.

- `app-secure/` : application Node.js (Express) déployée par ArgoCD
- `app-sec/`, `app-vuln/` : deux applications Flask, l'une passe le scan Trivy, l'autre est bloquée
- `manifests/` : Deployment, Service et Application ArgoCD
- `.github/workflows/` : `ci-cd.yml` (build, scan, push, mise à jour du tag) et `trivy-scan.yml` (matrice Python)
