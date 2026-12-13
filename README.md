# Node.js EKS CI/CD with Prometheus Metrics

An Amazon EKS deployment example for a containerized Express service. GitHub Actions builds the image, pushes it to Amazon ECR, authenticates to AWS with OIDC, and deploys the Helm chart. The application exposes Prometheus metrics through `prom-client`.

## Application endpoints

| Endpoint | Purpose |
| --- | --- |
| `/` | Basic application response. |
| `/health` | Health-check endpoint. |
| `/metrics` | Prometheus-formatted process and HTTP request metrics. |

## CI/CD workflow

Manually dispatch `.github/workflows/cicd.yml` from the Actions tab when you intentionally want to deploy this observability variant:

1. Checks out the source.
2. Assumes the configured AWS IAM role using GitHub OIDC.
3. Logs in to Amazon ECR.
4. Builds and pushes the Docker image.
5. Updates kubeconfig for the configured EKS cluster.
6. Deploys `helm/node-app` and checks rollout status.

## GitHub configuration

Set the repository secret `AWS_ROLE_ARN` to the IAM role trusted for GitHub Actions OIDC. Scope the role trust policy to this repository and intended branch. Review the AWS account, region, ECR repository, and EKS cluster values in the workflow before enabling it.

## Run locally

```bash
npm ci
npm start
```

Open [http://localhost:3000/health](http://localhost:3000/health) and [http://localhost:3000/metrics](http://localhost:3000/metrics).

## Docker

```bash
docker build -t nodejs-eks-cicd .
docker run --rm -p 3000:3000 nodejs-eks-cicd
```

## Production hardening

- Deploy immutable commit-SHA image tags instead of relying only on `latest`.
- Pin all third-party GitHub Actions to verified commit SHAs.
- Protect `main`, require CI checks, and use least-privilege AWS permissions.
- Restrict access to the metrics endpoint to the monitoring system; do not expose it publicly without an access policy.

Never commit AWS credentials, private keys, kubeconfig files, or Terraform state.
