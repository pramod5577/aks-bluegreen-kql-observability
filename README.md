# AKS Microservices with Zero-Downtime Blue/Green Deployment & KQL Observability

Production-grade Azure Kubernetes Service (AKS) architecture provisioned via Terraform with **Azure Container Registry (ACR)** RBAC integration, **zero-downtime Blue/Green traffic cutover/rollback**, and **Azure Monitor Container Insights (KQL)** telemetry.

## Architecture Diagram

``````mermaid
flowchart TB
    Eng[DevOps Engineer] --> TF[Terraform IaC]
    TF --> RG[rg-aks-bluegreen-obs]
    RG --> ACR[Azure Container Registry]
    RG --> LAW[Log Analytics: Container Insights]
    RG --> AKS[AKS: aks-bluegreen-01]
    ACR -.->|AcrPull RBAC| AKS
    AKS -->|Logs & Perf| LAW
    AKS --> LB[LoadBalancer: svc-webapp-live]
    LB -->|Active: slot=blue| Blue[webapp-blue v1.0]
    LB -.->|Cutover: slot=green| Green[webapp-green v2.0]
    LAW --> KQL[KQL: KubePodInventory / ContainerLogV2 / Perf]
``````

## Verification Proof
See [AKS Blue/Green Deployment & KQL Observability Verification Proof](docs/aks-bluegreen-kql-proof.md).

## Visual Architecture
![AKS Blue/Green Architecture](docs/architecture-diagram.png)

## Verification Proof
See [AKS Blue/Green Deployment & KQL Observability Verification Proof](docs/aks-bluegreen-kql-proof.md).
