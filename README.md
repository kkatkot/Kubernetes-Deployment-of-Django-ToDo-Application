# Kubernetes Deployment of Django ToDo Application

## Overview

A cloud-native deployment project focused on packaging, configuring, and deploying a Django-based ToDo application and MySQL database on Kubernetes using Helm. The project demonstrates Kubernetes administration, Helm chart development, infrastructure automation, application scaling, storage management, and workload scheduling.

## Project Highlights

* Deployed a containerized Django application on Kubernetes.
* Developed reusable Helm charts for application deployment and configuration management.
* Created a dedicated MySQL sub-chart with StatefulSet deployment.
* Implemented Kubernetes RBAC and Service Account configuration.
* Configured Horizontal Pod Autoscaling (HPA) for application scalability.
* Managed persistent storage using Persistent Volumes (PV) and Persistent Volume Claims (PVC).
* Implemented Kubernetes node scheduling using Affinity, Taints, and Tolerations.
* Automated deployment and environment bootstrap processes.
* Established chart dependencies between application and database services.

## Technologies Used

### Application

* Python
* Django
* Django REST Framework
* MySQL

### Containerization

* Docker

### Kubernetes

* Kubernetes
* Kind (Kubernetes in Docker)
* Deployments
* StatefulSets
* Services
* ConfigMaps
* Secrets
* Persistent Volumes (PV)
* Persistent Volume Claims (PVC)
* Horizontal Pod Autoscaler (HPA)
* RBAC
* Service Accounts
* Node Affinity
* Taints & Tolerations

### Infrastructure as Code

* Helm
* Helm Subcharts
* Helm Templating
* YAML Configuration Management

### Automation

* Bash Scripting
* Deployment Automation

## Architecture

The solution consists of:

* Django application deployed through a Helm chart
* MySQL database deployed as a Helm sub-chart
* Persistent storage for database workloads
* Autoscaling configuration for application workloads
* Configurable resource requests and limits
* Kubernetes-native security and access controls
* Automated deployment workflow

## Key DevOps Skills Demonstrated

* Kubernetes Cluster Management
* Helm Chart Development
* Infrastructure as Code (IaC)
* Container Orchestration
* Application Scaling
* Storage Management
* Secrets Management
* RBAC Configuration
* Workload Scheduling
* Deployment Automation
* Cloud-Native Architecture Design
