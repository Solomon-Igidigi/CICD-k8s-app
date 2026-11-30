# Containerized Nginx Application: GitHub Actions, Docker Hub and Kubernetes

This project demonstrates a container delivery workflow: GitHub Actions builds a Docker image when code is pushed to `main`, publishes the image to Docker Hub, and the image is then deployed manually to a local Minikube cluster.

> **Scope note:** The GitHub Actions workflow automates the build and image-push stages. Deployment to local Minikube is a separate manual step; this repository does not currently implement automated Kubernetes deployment from the workflow.

## Project goals

- Package a simple static web page into a Docker image.
- Automate image building and publishing with GitHub Actions.
- Store the image in Docker Hub.
- Deploy the published image to Kubernetes running locally in Minikube.
- Expose the application through a NodePort service.

## Architecture

```mermaid
flowchart LR
    DEV[Code change] --> GH[GitHub repository]
    GH -->|Push to main| GA[GitHub Actions]
    GA -->|Build image| DOCKER[Docker image]
    GA -->|Push| HUB[Docker Hub]
    HUB -->|Manual image pull by cluster| MK[Local Minikube]
    MK --> DEP[Kubernetes Deployment]
    DEP --> POD[Nginx pod]
    POD --> SVC[NodePort Service]
    CLIENT[Browser] -->|NodePort 30007| SVC
```

## Technology stack

- Git and GitHub
- GitHub Actions
- Docker
- Docker Hub
- Kubernetes
- Minikube and kubectl
- Nginx

## Repository structure

```text
.
├── .github/
│   └── workflows/
│       └── deploy.yaml
├── Dockerfile
├── index.html
├── deployment2.yaml
├── service.yaml
└── screenshots/
```

## How the application is containerized

The Dockerfile uses the lightweight `nginx:alpine` image and copies the project's HTML page into Nginx's default web root:

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
```

When the container starts, Nginx serves the page on port 80.

## Automated image build and publishing

The workflow is defined in [deploy.yaml](.github/workflows/deploy.yaml).

### Trigger

A push to the `main` branch starts the GitHub Actions workflow.

### Workflow stages

1. Check out the repository.
2. Authenticate to Docker Hub using GitHub Actions secrets.
3. Build the Docker image.
4. Push the image to Docker Hub.

The workflow uses these repository secrets:

| Secret | Purpose |
|---|---|
| `DOCKER_USERNAME` | Docker Hub username |
| `DOCKER_PASSWORD` | Docker Hub access token or password accepted by the login action |

Do not place credentials directly in workflow files or commit them to the repository. Prefer a Docker Hub access token with the minimum required permissions.

The current workflow publishes the image using the `v3` tag:

```text
solzate7762/k8s-app:v3
```

### Workflow configuration

The actual workflow is maintained in `.github/workflows/deploy.yaml`. Its key build and publish commands are:

```bash
docker build -t ${DOCKER_USERNAME}/k8s-app:v3 .
docker push ${DOCKER_USERNAME}/k8s-app:v3
```

GitHub Actions supplies the username through the configured secret at runtime.

## Deploying to local Minikube

The Kubernetes deployment manifest is [deployment2.yaml](deployment2.yaml). It defines:

- A Deployment named `k8s-app-deployment`.
- One replica.
- A container named `k8s-app`.
- Image `solzate7762/k8s-app:v3`.
- Container port 80.
- `imagePullPolicy: Always`, so Kubernetes checks the registry for the image when starting the container.

Apply the deployment:

```bash
kubectl apply -f deployment2.yaml
```

Expose the application using the NodePort Service in [service.yaml](service.yaml):

```bash
kubectl apply -f service.yaml
```

The service maps port 80 to NodePort 30007.

Check the resources:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

Retrieve the service URL from Minikube:

```bash
minikube service k8s-app-service --url
```

Open the returned URL in a browser to verify the application.

> The Kubernetes deployment is performed manually against the local Minikube environment. The GitHub Actions workflow does not connect to or deploy into Minikube.

## Evidence

### Docker Hub image
![Docker Hub repository](screenshots/docker%20repo.png)

### Minikube deployment
![Minikube dashboard](screenshots/minikube%20dashboard.png)

## Updating the application

After changing the HTML or Dockerfile, push the changes to `main`. The workflow rebuilds and pushes the image using the same `v3` tag.

To refresh the local Kubernetes deployment after the new image is published, trigger a rollout:

```bash
kubectl rollout restart deployment/k8s-app-deployment
kubectl rollout status deployment/k8s-app-deployment
```

For a more reliable release process, use a unique image tag for each build (for example, a Git commit SHA) instead of continually reusing `v3`.

## Rollback

Kubernetes can roll back to a previous Deployment revision if one exists:

```bash
kubectl rollout history deployment/k8s-app-deployment
kubectl rollout undo deployment/k8s-app-deployment
```

A rollback changes the Deployment's pod template to a previous revision. Ensure the referenced image remains available in the registry.

## Troubleshooting

| Symptom | Checks |
|---|---|
| GitHub Actions login fails | Confirm the Docker Hub username and access token secrets are configured correctly |
| Image push is denied | Check token permissions and repository access in Docker Hub |
| Pod enters `ImagePullBackOff` | Check image name/tag, registry visibility, and cluster access to Docker Hub |
| Pod is not ready | Run `kubectl describe pod POD_NAME` and inspect events |
| Service is unreachable | Check `kubectl get svc`, Minikube status, and the NodePort mapping |

Useful commands:

```bash
kubectl describe deployment k8s-app-deployment
kubectl describe pod POD_NAME
kubectl logs POD_NAME
kubectl get events --sort-by=.metadata.creationTimestamp
```

## Current limitations and next improvements

This is a learning project with a deliberately simple application and a hybrid CI/manual-CD workflow.

Potential next steps:

1. Add automated tests or a workflow validation stage before building the image.
2. Tag images with the Git commit SHA and optionally maintain a `latest` tag.
3. Pin third-party GitHub Actions to reviewed versions or commit SHAs.
4. Add readiness and liveness probes to the Kubernetes Deployment.
5. Configure resource requests and limits.
6. Automate deployment to a reachable Kubernetes environment such as a managed cluster, using securely stored credentials and environment protections.
7. Add a rollback strategy and release approval process.

## Skills demonstrated

- Containerizing a web application with Docker
- Building and publishing container images
- GitHub Actions workflow configuration
- Managing CI credentials with GitHub Secrets
- Deploying workloads with Kubernetes manifests
- Exposing an application with a NodePort Service
- Inspecting pods, deployments, services, and rollout status
- Understanding the boundary between automated CI and manual CD

## Key learning

A CI pipeline can automate the repeatable process of building and publishing an image, while Kubernetes handles running and exposing that image. This project also demonstrates why it is important to describe the automation accurately: image delivery is automated here, while deployment to local Minikube remains a manual operation.
