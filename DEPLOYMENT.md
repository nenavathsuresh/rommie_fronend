# Frontend CI/CD to EKS

The GitHub Actions workflow at `.github/workflows/frontend-eks.yml` lints and builds the React app on pull requests. A push to `main` (or a manual run) also builds an image, pushes it to ECR, and rolls it out to EKS. The workflow assumes the GitHub repository contains this frontend at its root.

## GitHub configuration

Add these repository variables under **Settings → Secrets and variables → Actions → Variables**:

| Variable | Required | Example |
| --- | --- | --- |
| `AWS_REGION` | No | `ap-southeast-2` (default) |
| `ECR_REPOSITORY` | No | `rommie/frontend_repo` (default; create this ECR repository first) |
| `EKS_CLUSTER_NAME` | Yes | Your EKS cluster name |
| `K8S_NAMESPACE` | No | `default` (default) |
| `VITE_API_URL` | No (until the backend is deployed) | `https://api.example.com` |

Create a dedicated IAM user for this deployment. In **IAM → Users → [user] → Security credentials → Access keys → Create access key**, create a key for programmatic use and save both values; AWS shows the secret only once. In GitHub, add them under **Repository → Settings → Secrets and variables → Actions → Secrets** as `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`. Grant the IAM user ECR authorization token and image push permissions for the repository, `eks:DescribeCluster`, and Kubernetes access to apply Deployments and Services in the target namespace. Add the user's IAM ARN to the EKS cluster's access entries or `aws-auth` mapping as appropriate for the cluster.

Create the ECR repository before the first run. Limit the IAM user to this repository and cluster. AWS access keys are long-lived credentials; use a dedicated IAM user, never root keys, keep the keys only in GitHub secrets, and rotate or deactivate them when no longer needed. AWS recommends temporary role credentials where possible.

## Deployment behavior

The workflow tags each image with the commit SHA, applies `k8s/`, updates the Deployment image, and waits for rollout completion. The Service is `LoadBalancer`; EKS provisions an AWS load balancer and exposes its address in:

```sh
kubectl -n default get service rtt-frontend
```

Replace `default` with `K8S_NAMESPACE` if configured. AWS load balancers can incur charges. The API URL is compiled into the frontend at build time, so point it at a backend reachable by the users' browsers and configure backend CORS to allow the frontend origin.

The frontend can be deployed before the backend. Leave `VITE_API_URL` unset for now; the static site will deploy, but login and other API-backed features will not work until the backend is deployed and its browser-reachable URL is set as `VITE_API_URL`. Push the change to `main` or run **Actions → Frontend CI/CD to EKS → Run workflow** on `main`. After it succeeds, get the frontend load balancer address with `kubectl -n <namespace> get service rtt-frontend`.
