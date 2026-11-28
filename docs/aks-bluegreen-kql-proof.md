# AKS Blue/Green Deployment & KQL Observability Verification Proof

Verified live on Azure (Central India) across aks-bluegreen-01 and law-aks-obs-72372:

1. **Terraform IaC & RBAC:** Provisioned rg-aks-bluegreen-obs, aks-bluegreen-01 (Standard_D2s_v4, OIDC + Workload Identity), acrbluegreen72372 with AcrPull role assignment, and law-aks-obs-72372.
2. **Zero-Downtime Blue/Green Cutover & Rollback:** Deployed 2 replicas of webapp-blue (v1.0) and 2 replicas of webapp-green (v2.0) behind LoadBalancer svc-webapp-live (4.186.52.28), switching live traffic between slot=blue and slot=green via kubectl patch.
3. **Azure Monitor Container Insights (KQL):** Verified live stdout NGINX access log ingestion in law-aks-obs-72372 using ContainerLog.
