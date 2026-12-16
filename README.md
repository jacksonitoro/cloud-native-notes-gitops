# Cloud Native Notes — GitOps

GitOps deployment configuration for the Cloud Native Bootcamp.

## Application

- Image: jaydaniel10/cloud-native-notes:4.0
- Namespace: cloud-native-notes
- GitOps controller: Argo CD
- Git branch: main

## Purpose

Argo CD continuously reconciles Kubernetes resources
against the configuration stored in this repository.

## Security

Do not commit Kubernetes Secret values, TLS private keys,
database backups, or credentials.
