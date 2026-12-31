# AWS Keyless OIDC CI/CD Pipeline

Zero-static-key CI/CD pipeline that deploys a static site from **GitHub Actions** to **Amazon S3** using **OpenID Connect (OIDC)** federation and short-lived AWS STS credentials.

## Why Keyless OIDC?
Traditional CI/CD setups store long-lived IAM User access keys (`AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`) in GitHub Secrets—creating rotation overhead and blast-radius risk if leaked. With OIDC, GitHub mints a short-lived signed JWT per workflow run, and AWS STS exchanges it for temporary role credentials that automatically expire.

## Architecture Flow
1. A push to `main` triggers `.github/workflows/deploy.yml`.
2. GitHub Actions requests an OIDC JWT (`id-token: write`) scoped to this repository and branch.
3. `aws-actions/configure-aws-credentials@v6` calls `sts:AssumeRoleWithWebIdentity` against AWS IAM.
4. AWS verifies the token's `aud` (`sts.amazonaws.com`) and immutable `sub` claim (`owner_id` + `repo_id` + `refs/heads/main`).
5. AWS issues temporary credentials for the IAM Role, which syncs `site/` to the private S3 bucket.

## Security Controls
* **Zero static AWS keys** in GitHub Secrets or code.
* **Immutable repository scoping** using GitHub `owner_id` and `repo_id` in the IAM Trust Policy to prevent repository-rename or account-takeover hijacking.
* **Branch-locked deployments** restricted strictly to `refs/heads/main`.
* **Least-privilege IAM policy** granting only `s3:ListBucket`, `s3:PutObject`, and `s3:DeleteObject` on a single bucket.
* **Log & repo hygiene** with `mask-aws-account-id: true`, private S3 bucket (`Block all public access`), and sanitized policy templates.

## Repository Structure
* `.github/workflows/deploy.yml` — Keyless OIDC deployment workflow
* `iam/trust-policy.json` — Sanitized OIDC IAM Trust Policy template
* `iam/permissions-policy.json` — Sanitized least-privilege S3 inline policy
* `site/index.html` — Sample static site synced to S3

## Setup Overview
1. Create a private S3 bucket in your target AWS region (e.g., `ap-south-1`).
2. Add GitHub (`https://token.actions.githubusercontent.com`) as an IAM OIDC Identity Provider with audience `sts.amazonaws.com`.
3. Create an IAM Role using `iam/trust-policy.json` (with your immutable GitHub IDs) and attach `iam/permissions-policy.json`.
4. Add `AWS_ROLE_ARN` and `S3_BUCKET_NAME` to **GitHub → Settings → Secrets and variables → Actions**.
5. Push to `main` and verify `aws sts get-caller-identity` returns an `AROA...` assumed-role session in the Actions logs.
