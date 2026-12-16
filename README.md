# Day 18: Kubernetes ConfigMaps, Secrets & Namespaces

## Project Overview

This hands-on project demonstrates how Kubernetes manages application configuration across separate development and production environments using ConfigMaps, Secrets, and Namespaces.

The same Nginx Deployment runs in both namespaces but displays different website content and uses different environment configurations.

## Objectives

- Create isolated `dev` and `prod` namespaces.
- Manage application configuration using ConfigMaps.
- Inject environment variables using ConfigMap references.
- Manage sensitive configuration using Kubernetes Secrets.
- Mount ConfigMaps as files inside containers.
- Understand how configuration updates affect running Pods.

## Architecture

```text
                 Kubernetes Cluster
                         |
             +-----------+-----------+
             |                       |
          DEV Namespace           PROD Namespace
             |                       |
        ConfigMap: site          ConfigMap: site
        Secret: db-secret        Secret: db-secret
             |                       |
        Deployment: web         Deployment: web
             |                       |
        Nginx: 1.27              Nginx: 1.27
             |                       |
        DEV Website              PROD Website
        Port: 8081               Port: 8082
```

## Technologies Used

- Kubernetes
- kind (Kubernetes in Docker)
- Docker
- Nginx 1.27
- YAML
- kubectl
- Ubuntu on WSL2

## Project Structure

```text
day18-configmaps-secrets-namespaces/
├── configmap-dev.yaml
├── configmap-prod.yaml
├── deployment.yaml
└── README.md
```

## 1. Create Namespaces

```bash
kubectl create namespace dev
kubectl create namespace prod
```

Namespaces provide logical isolation between development and production resources.

## 2. Create ConfigMaps

Two ConfigMaps named `site` were created, one in each namespace.

**DEV configuration:**

- APP_ENV: `dev-updated`
- Website: Hello from UPDATED DEV

**PROD configuration:**

- APP_ENV: `prod`
- Website: Hello from PROD

Apply the configuration:

```bash
kubectl apply -f configmap-dev.yaml -n dev
kubectl apply -f configmap-prod.yaml -n prod
```

## 3. Create Kubernetes Secrets

Dummy development and production Secrets were created separately.

```bash
kubectl create secret generic db-secret \
  --from-literal=password=<dummy-dev-password> -n dev

kubectl create secret generic db-secret \
  --from-literal=password=<dummy-prod-password> -n prod
```

**Security note:** Only dummy credentials were used for this exercise. Secret values are not included in this repository.

## 4. Deploy Nginx in Both Namespaces

The same `deployment.yaml` was applied to both namespaces.

```bash
kubectl apply -f deployment.yaml -n dev
kubectl apply -f deployment.yaml -n prod
```

The Deployment uses:

- Image: `nginx:1.27`
- Replicas: 1
- ConfigMap references for application configuration.
- Secret references for the database password.
- ConfigMap volume mounted at `/usr/share/nginx/html`.

## 5. Verify Both Environments

Start port forwarding in separate terminals:

**DEV:**

```bash
kubectl port-forward -n dev deploy/web 8081:80
```

**PROD:**

```bash
kubectl port-forward -n prod deploy/web 8082:80
```

Test the websites:

```bash
curl http://localhost:8081
curl http://localhost:8082
```

Verify application environment variables:

```bash
kubectl exec -n dev deploy/web -- printenv APP_ENV
kubectl exec -n prod deploy/web -- printenv APP_ENV
```

### Observed Results

| Configuration | DEV | PROD |
|---|---|---|
| Namespace | dev | prod |
| Nginx image | 1.27 | 1.27 |
| APP_ENV | dev-updated | prod |
| Website content | UPDATED DEV | PROD |
| Pod status | Running | Running |

## 6. ConfigMap Update Experiment

The DEV ConfigMap was edited:

```bash
kubectl edit configmap site -n dev
```

Updated values:

```yaml
data:
  APP_ENV: dev-updated
  index.html: |
    <h1>Hello from UPDATED DEV</h1>
    <p>Configuration Update Test - Day 18</p>
```

After waiting for Kubernetes to refresh the mounted ConfigMap volume, the updated website content appeared automatically.

However, the existing container environment variable still showed the old value.

To load the updated environment variable, the Deployment was restarted:

```bash
kubectl rollout restart deployment/web -n dev
kubectl rollout status deployment/web -n dev
```

After the restart:

```bash
kubectl exec -n dev deploy/web -- printenv APP_ENV
```

Result:

```text
dev-updated
```

### Key Observation

- ConfigMap mounted as a volume: files update eventually.
- ConfigMap injected as an environment variable: existing containers do not automatically receive updated values.
- Restarting the Pod allows environment variables to load the latest ConfigMap values.

## 7. Kubernetes Verification Commands

```bash
kubectl get namespaces
kubectl get configmaps -n dev
kubectl get configmaps -n prod
kubectl get secrets -n dev
kubectl get secrets -n prod
kubectl get deployments -n dev
kubectl get deployments -n prod
kubectl get pods -n dev
kubectl get pods -n prod
```

## 8. Interview Questions and Answers

**Q1. What is a ConfigMap?**

A ConfigMap stores non-sensitive configuration data as key-value pairs. It helps separate application configuration from container images.

**Q2. What is a Kubernetes Secret?**

A Secret stores sensitive information such as passwords, tokens, and credentials. Access should be restricted using RBAC and appropriate security controls.

**Q3. What is the difference between ConfigMap and Secret?**

ConfigMaps are intended for non-sensitive configuration, while Secrets are intended for sensitive data. Kubernetes Secret data is base64-encoded by default, which is not encryption.

**Q4. Why must ConfigMaps and Secrets exist in the same namespace as the Pod?**

ConfigMap and Secret references are namespace-scoped. A Pod cannot directly reference these resources from another namespace.

**Q5. What is the difference between environment variables and mounted configuration files?**

Environment variables are loaded when a container starts. Mounted ConfigMap files can be refreshed by Kubernetes after a short delay.

**Q6. Why does changing a ConfigMap not automatically update an existing environment variable?**

Environment variables are established when the container starts. Updating the ConfigMap does not modify the environment of an already-running process.

**Q7. Why is base64 encoding not enough to secure a Kubernetes Secret?**

Base64 is an encoding format, not encryption. Anyone who can access the encoded value can decode it. Additional protections such as RBAC and encryption at rest are important.

**Q8. What can cause CreateContainerConfigError?**

A missing ConfigMap or Secret, an incorrect resource name, or a missing referenced key can prevent Kubernetes from creating the container.

## 9. Security Considerations

- Use dummy credentials for practice.
- Never commit real passwords or tokens to GitHub.
- Restrict Secret access using Kubernetes RBAC.
- Enable encryption at rest for Secrets in production.
- Consider dedicated secret-management solutions for production workloads.

## 10. Cleanup

After saving all screenshots and project evidence:

```bash
kubectl delete namespace dev
kubectl delete namespace prod
```

**Warning:** Deleting these namespaces also deletes all resources inside them.

Do not execute cleanup until the evidence has been saved.

## Key Learnings

Through this practical exercise, I learned how to:

- Separate development and production workloads using Namespaces.
- Manage configuration using ConfigMaps.
- Inject sensitive values using Secrets.
- Mount configuration files into containers.
- Deploy the same application across multiple environments.
- Understand configuration refresh behaviour.
- Restart Deployments to load updated environment variables.

---

**DevOps Winter Arc — Day 18 Completed**

Learning Kubernetes one practical step at a time.
