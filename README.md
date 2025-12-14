# Enterprise Event-Driven Platform

## Overview
This project demonstrates a production-grade, event-driven platform built on AWS.
The system is designed to showcase senior-level DevOps practices, including
infrastructure as code, Kubernetes operations, Kafka-based asynchronous communication,
GitOps, security, and observability.

The main goal of the platform is to decouple services, improve scalability, and
increase reliability using an event-driven architecture.

---

## Architecture
The platform runs on AWS and follows a secure, multi-AZ design.

**Core components:**
- Amazon VPC (multi-AZ, public and private subnets)
- Amazon EKS (private Kubernetes cluster)
- Amazon MSK (Kafka)
- Amazon RDS (PostgreSQL)
- Application Load Balancer + Ingress
- GitHub Actions for CI
- ArgoCD for GitOps-based CD
- Prometheus, Grafana, and Loki for observability

**High-level flow:**

