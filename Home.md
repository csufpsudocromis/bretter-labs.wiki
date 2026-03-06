# Bretter Labs Wiki

Technical reference for deploying and operating Bretter Labs on Kubernetes.

Repository:

- https://github.com/csufpsudocromis/bretter-labs

## Start here

- [Architecture](Architecture)
- [Operations Runbook](Operations-Runbook)
- [VM Image Formats](VM-Image-Formats)

## Documentation map

- [Getting Started](Getting-Started)
- [Deployment](Deployment)
- [Setup Script](Setup-Script)
- [Setup Environment Reference](Setup-Environment-Reference)
- [Configuration](Configuration)
- [API Reference](API-Reference)
- [VM Lifecycle and Status](VM-Lifecycle-and-Status)
- [Storage and Image Pipeline](Storage-and-Image-Pipeline)
- [Screenshots and Diagrams](Screenshots-and-Diagrams)
- [Monitoring and Alerts](Monitoring-and-Alerts)
- [Usage](Usage)
- [Backup and Restore](Backup-and-Restore)
- [Upgrade and Rollback](Upgrade-and-Rollback)
- [Disaster Recovery](Disaster-Recovery)
- [Troubleshooting](Troubleshooting)

## Current platform summary

- Kubernetes-native VM and container lab orchestration
- Secure cookie-based auth and connect sessions
- Per-user single active lab enforcement
- Admin visibility for resources, alerts, and capped error logs

## Architecture diagram

```mermaid
flowchart LR
  U[User Browser] --> FE[Frontend]
  FE --> BE[FastAPI Backend]
  BE --> DB[(Postgres/SQLModel)]
  BE --> K8S[Kubernetes API]
  K8S --> VM[VM Runner Pods]
  K8S --> CT[Container Lab Pods]
  K8S --> ST[(PVC/StorageClass)]
```
