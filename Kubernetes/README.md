# Homework 10 — Kubernetes and Model Serving

## Objective

Deploy a pre-trained lead-scoring machine learning model on a local Kubernetes cluster using Docker, kind and kubectl.

## Technologies

- Python
- FastAPI
- Docker
- Kubernetes
- kind
- kubectl
- Horizontal Pod Autoscaler (HPA)

## Environment

| Tool | Version |
|---|---|
| Docker | 29.9.3 |
| kind | 0.33.0 |
| kubectl | v1.36.1 |
| Python (local) | 3.15.0 |
| Kubernetes cluster | v1.37.0 |

## Deployment Configuration

- Cluster name: `mlzoomcamp-2026`
- Docker image: `zoomcamp-model:2026-hw10`
- Deployment: `subscription`
- Service type: `ClusterIP`
- Container port: `9696`
- Service port: `80`
- Readiness probe: `/health`
- HPA minimum replicas: 1
- HPA maximum replicas: 3
- Target CPU utilization: 20%

## Inference Results

| Environment | Conversion probability | Prediction |
|---|---:|---|
| Docker | 0.769799 | True |
| Kubernetes | 0.769799 | True |

The predictions are identical in both environments, confirming inference consistency after deployment.

## Homework Answers

| Question | Answer |
|---|---|
| Q1 | 0.770 |
| Q2 | kind 0.33.0, kubectl v1.36.1 |
| Q3 | Pod |
| Q4 | ClusterIP |
| Q5 | kind load docker-image |
| Q6 | 9696 |
| Q7 | app: subscription |
| Q8 | 3 |

## Conclusion

This homework demonstrates how to deploy and expose a machine learning API using Kubernetes. It also introduces horizontal autoscaling based on CPU utilization.

The HPA was successfully configured. However, CPU metrics were unavailable, so dynamic scaling was not tested.

The model produced identical predictions in Docker and Kubernetes, demonstrating consistent inference across both deployment environments.

## Reference

DataTalksClub — Machine Learning Zoomcamp 2026  
Module 10: Kubernetes and Model Serving.