# EKS + GitHub OIDC + AWS Secrets Manager — Setup Guide

This README explains two related workflows for Amazon EKS:

1. Configure GitHub Actions OIDC to assume an AWS role for CI/CD that can deploy to an EKS cluster.
2. Store MySQL credentials in AWS Secrets Manager and make them available to pods running on EKS using IRSA + Secrets Store CSI Driver (AWS provider).

Prerequisites
- AWS account with admin or sufficient IAM permissions
- An existing EKS cluster (name: my-cluster) or ability to create one
- kubectl, eksctl, aws CLI, helm installed locally
- GitHub repository with Actions enabled
- Helm 3

Part A — GitHub Actions OIDC for EKS deployments
Overview
GitHub Actions supports OIDC tokens from token.actions.githubusercontent.com. Configure an IAM role that trusts GitHub's OIDC provider and limit access to a specific repository and refs. Use the role in Actions to run aws and kubectl commands without storing long-lived AWS credentials in GitHub.

Steps
1. Create an IAM OIDC identity provider for GitHub Actions (console or AWS CLI).

- Console: IAM -> Identity providers -> Add provider:
  - Provider type: OIDC
  - Provider URL: https://token.actions.githubusercontent.com
  - Audience: sts.amazonaws.com

- (Optional CLI) You may need the provider thumbprint; using the console is simpler.

2. Create an IAM role for GitHub Actions with a trust policy that restricts the repo and branch.

Example trust policy (replace OWNER/REPO and branch or use refs/*):

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::YOUR_ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:OWNER/REPO:ref:refs/heads/main"
        },
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        }
      }
    }
  ]
}
```

3. Attach a policy to the role giving it the permissions the workflow needs (e.g., EKS describe, update kubeconfig, iam:PassRole, ECR push, etc.). Keep permissions principle of least privilege.

Example minimal inline policy for cluster operations (customize):

```
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": [ "eks:DescribeCluster" ], "Resource": "*" },
    { "Effect": "Allow", "Action": [ "iam:PassRole" ], "Resource": "*" }
  ]
}
```

4. Grant the IAM role access to the EKS cluster (map role to Kubernetes RBAC).
- Using eksctl:
  eksctl create iamidentitymapping --cluster my-cluster --arn arn:aws:iam::YOUR_ACCOUNT_ID:role/ROLE_NAME --username github-actions --group system:masters

Or edit the aws-auth ConfigMap to map the role ARN to a Kubernetes group.

5. Example GitHub Actions workflow using the role (place in .github/workflows/deploy.yml):

```yaml
name: Deploy to EKS
on:
  push:
    branches: [ main ]

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Configure AWS credentials from OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::YOUR_ACCOUNT_ID:role/ROLE_NAME
          aws-region: us-west-2

      - name: Update kubeconfig
        run: |
          aws eks update-kubeconfig --name my-cluster --region us-west-2

      - name: Deploy manifests
        run: |
          kubectl apply -f k8s/
```

Notes
- Restrict the trust policy's `sub` condition to the specific repo, and optionally to a specific environment or ref for better security.

Part B — Store MySQL credentials in AWS Secrets Manager and access them from EKS
Overview
Store DB credentials in Secrets Manager. Use IRSA (IAM Roles for Service Accounts) so pods can assume an IAM role that has permission to read the secret. Use the Secrets Store CSI Driver (AWS provider) to mount secrets into pods (or sync them into Kubernetes Secrets).

Steps
1. Create the secret in AWS Secrets Manager

Example (AWS CLI):

aws secretsmanager create-secret --name prod/mysql --description "MySQL prod creds" --secret-string '{"username":"dbuser","password":"S3cureP@ss","host":"mysql.prod.internal","port":3306,"dbname":"mydb"}'

Note the secret ARN in the command output — you will use it in Kubernetes manifests.

2. Enable OIDC provider for your EKS cluster (IRSA prerequisite)

Using eksctl (recommended):

eksctl utils associate-iam-oidc-provider --cluster my-cluster --approve

3. Create an IAM policy that grants read access to the specific secret

Example policy JSON (save as secrets-manager-read.json):

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret"
      ],
      "Resource": "arn:aws:secretsmanager:REGION:ACCOUNT_ID:secret:prod/mysql*"
    },
    {
      "Effect": "Allow",
      "Action": ["kms:Decrypt"],
      "Resource": "*"
    }
  ]
}
```

Create the policy:
aws iam create-policy --policy-name SecretsManagerReadMySQL --policy-document file://secrets-manager-read.json

4. Create an IAM role for a Kubernetes service account and attach the policy

Using eksctl (automates trust policy and annotation):

eksctl create iamserviceaccount \
  --cluster my-cluster \
  --namespace app-namespace \
  --name secrets-sa \
  --attach-policy-arn arn:aws:iam::ACCOUNT_ID:policy/SecretsManagerReadMySQL \
  --approve

This creates a Kubernetes service account `secrets-sa` in `app-namespace` annotated with the role ARN.

5. Install Secrets Store CSI Driver and AWS provider

helm repo add secrets-store-csi-driver https://kubernetes-sigs.github.io/secrets-store-csi-driver/charts
helm repo add aws-secrets-manager-csi-driver https://kubernetes-sigs.github.io/secrets-store-csi-driver-provider-aws
helm repo update

# Install CSI driver
helm install csi-secrets-store secrets-store-csi-driver/secrets-store-csi-driver --namespace kube-system

# Install AWS provider (provider-aws)
kubectl apply -f https://raw.githubusercontent.com/aws/secrets-store-csi-driver-provider-aws/main/deployment/aws-provider-installer.yaml

(Alternatively, follow latest provider docs — some repos provide helm charts.)

6. Create SecretProviderClass mapping to the Secrets Manager secret

Example SecretProviderClass (replace REGION and ACCOUNT and secret ARN):

```yaml
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: mysql-secret-provider
  namespace: app-namespace
spec:
  provider: aws
  parameters:
    objects: |
      - objectName: "arn:aws:secretsmanager:us-west-2:ACCOUNT_ID:secret:prod/mysql"
        objectType: "secretsmanager"
```

7. Example Deployment that mounts the secret as files

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: secrets-sa
  namespace: app-namespace

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
  namespace: app-namespace
spec:
  replicas: 1
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      serviceAccountName: secrets-sa
      containers:
      - name: app
        image: nginx:alpine
        volumeMounts:
        - name: secrets-store-inline
          mountPath: "/mnt/secrets"
          readOnly: true
      volumes:
      - name: secrets-store-inline
        csi:
          driver: secrets-store.csi.k8s.io
          readOnly: true
          volumeAttributes:
            secretProviderClass: "mysql-secret-provider"
```

Files will be mounted under /mnt/secrets. The provider typically writes the secret value into a file named by the secret key (e.g., `username`, `password`) or a single file containing the full JSON string depending on how the provider returns it.

8. (Optional) Sync CSI-mounted secrets into Kubernetes Secret

The CSI driver has a `sync` feature to create a Kubernetes Secret from the provider data. Example SecretProviderClass with `secretObjects` to sync into a Kubernetes Secret is documented in the Secrets Store CSI Driver README.

9. Application consumption
- Option A: Read mounted files directly (e.g., /mnt/secrets/username)
- Option B: Use sync to create a Kubernetes Secret and reference it in envFrom or env in Pod spec.

Troubleshooting
- If pods cannot access the secret: verify the service account has the correct IAM role ARN annotation (eksctl creates it), and the role has the SecretsManager policy.
- Check logs for the secrets-store-csi driver and provider pod: kubectl -n kube-system logs <provider-pod>
- Ensure cluster OIDC provider is associated for IRSA: eksctl utils associate-iam-oidc-provider

Security notes
- Restrict IAM policies to least privilege (target specific secret ARNs, not *).
- Use GitHub OIDC conditions to scope which repositories and refs can assume the deployment role.
- Rotate DB passwords regularly and use Secrets Manager rotation if desired.

References
- GitHub OIDC docs: https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/about-security-hardening-with-openid-connect
- AWS IRSA docs: https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html
- Secrets Store CSI Driver: https://github.com/kubernetes-sigs/secrets-store-csi-driver
- AWS provider for CSI driver: https://github.com/aws/secrets-store-csi-driver-provider-aws

If you want, provide the exact cluster name, AWS account ID, region, GitHub repo, and I will generate the exact CLI commands and YAMLs with values filled in.
