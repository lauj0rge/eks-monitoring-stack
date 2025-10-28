[![Terraform Version](https://img.shields.io/badge/terraform-≥1.5-blue?logo=terraform)](https://github.com/hashicorp/terraform)
[![Helm Version](https://img.shields.io/badge/helm-v3-blue?logo=helm)](https://helm.sh)
[![Kubernetes Compatible](https://img.shields.io/badge/Kubernetes-%3E%3D1.28-326CE5.svg?logo=kubernetes)](https://kubernetes.io)
[![AWS](https://img.shields.io/badge/AWS-EKS-orange?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/eks/)
[![Prometheus](https://img.shields.io/badge/Monitoring-Prometheus-E6522C?logo=prometheus)](https://prometheus.io)
[![Grafana](https://img.shields.io/badge/Dashboards-Grafana-F46800?logo=grafana)](https://grafana.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![CI](https://img.shields.io/github/actions/workflow/status/lauj0rge/terraform-aws-eks-observability/ci.yml?label=CI%20Build)](https://github.com/lauj0rge/terraform-aws-eks-observability/actions)

# EKS Observability

A Terraform module that deploys **Prometheus**, **Alertmanager**, and **Grafana** on an existing **Amazon EKS** cluster.
It provides a ready-to-use observability stack with dashboards, alerts, and metrics collection following Kubernetes best practices.

> ☁️ AWS EKS native
> 📈 Prometheus metrics & Grafana dashboards
> ⚙️ Fully IaC-driven with Terraform
> 🔒 Secure via IAM Roles for Service Accounts (IRSA)

---

## Overview

This module bootstraps monitoring and alerting into an existing EKS cluster.
It installs Prometheus and Grafana via Helm, exposes metrics endpoints for pods and nodes, and optionally integrates with Alertmanager or external monitoring systems (e.g. AWS Managed Prometheus).

### Components

* **Prometheus:** scrapes Kubernetes metrics and custom application exporters
* **Grafana:** dashboards for cluster, pods, and node metrics
* **Alertmanager:** routes alerts via email, Slack, or SNS
* **IAM & IRSA:** optional configuration for secure AWS integration

---

## Architecture

```
      ┌──────────────────────────────┐
      │        EKS Cluster           │
      │ ┌───────────┐  ┌───────────┐ │
      │ │ Prometheus│  │ AlertMgr  │ │
      │ └───────────┘  └───────────┘ │
      │        │ Metrics  ▲ Alerts   │
      │        ▼          │          │
      │    ┌──────────────┐          │
      │    │   Grafana    │          │
      │    └──────────────┘          │
      └──────────────────────────────┘
                ▲
                │
          AWS CloudWatch / SNS (optional)
```

---

## Usage

```hcl
module "observability" {
  source = "github.com/lauj0rge/terraform-aws-eks-observability"

  cluster_name   = "my-eks-cluster"
  region         = "eu-west-1"
  grafana_admin_password = "StrongPassw0rd!"
  enable_alertmanager     = true
}
```

Then:

```bash
terraform init
terraform apply
```

Access Grafana via the LoadBalancer URL in outputs:

```bash
terraform output grafana_url
```

---

## Example Outputs

| Output                 | Description                     |
| ---------------------- | ------------------------------- |
| `grafana_url`          | External endpoint to Grafana UI |
| `prometheus_service`   | Prometheus service name         |
| `alertmanager_service` | Alertmanager service name       |

---

## Extend

Add dashboards or exporters by extending Helm values:

```hcl
extra_scrape_configs = file("${path.module}/configs/additional-scrapes.yaml")
grafana_dashboards_path = "./dashboards"
```

You can integrate with:

* AWS Managed Prometheus (AMP)
* AWS Managed Grafana (AMG)
* OpenTelemetry Collector

---

## Requirements

* Terraform ≥ 1.5
* AWS CLI configured
* EKS cluster already deployed
* `kubectl` and `helm` installed

---


