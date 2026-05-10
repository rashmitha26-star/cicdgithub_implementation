# GitHub CI/CD Pipeline — Complete Step-by-Step Guide
### 6 Years Experience | Basic to Advanced | Manual + Terraform for every AWS resource

---

## What is CI/CD and Why Do We Need It?
## Helps to go though the implementation of the github cicd pipelines.
**CI (Continuous Integration)** = Every time a developer pushes code, it automatically builds and tests it.  
**CD (Continuous Delivery/Deployment)** = After tests pass, it automatically deploys to servers.

**Without CI/CD (manual process):**
1. Developer writes code
2. Manually runs tests on their laptop
3. Manually builds a JAR/Docker image
4. SSH into server and manually deploy
5. Hope nothing breaks

**With CI/CD:**
1. Developer pushes code to GitHub
2. Everything above happens automatically in 12 minutes
3. If anything fails, deployment stops and team gets notified

---

## The Full Pipeline — Plain English

```
You push code to GitHub
        ↓
GitHub Actions wakes up automatically
        ↓
Step 1: Download your code onto a fresh Linux machine (runner)
        ↓
Step 2: Run all unit tests — if any fail, STOP here
        ↓
Step 3: Scan code for security vulnerabilities (SonarQube)
        ↓
Step 4: Build a Docker image of your app
        ↓
Step 5: Scan the Docker image for CVEs (Trivy)
        ↓
Step 6: Push Docker image to AWS ECR (like DockerHub but private)
        ↓
Step 7: Deploy to DEV environment on Kubernetes (EKS)
        ↓
Step 8: Run smoke tests — is the app responding?
        ↓
Step 9: Deploy to STAGING — run full integration tests
        ↓
Step 10: Wait for manual approval (a human clicks Approve in GitHub)
        ↓
Step 11: Deploy to PRODUCTION
        ↓
Step 12: Run health checks — if fail, auto-rollback
        ↓
Step 13: Send Slack notification to team
```

---

## What is OIDC and Why Do We Use It?

### The Problem First

To deploy to AWS from GitHub Actions, your pipeline needs AWS credentials.

**Bad way (what beginners do):**
```yaml
# NEVER DO THIS
env:
  AWS_ACCESS_KEY_ID: AKIAIOSFODNN7EXAMPLE
  AWS_SECRET_ACCESS_KEY: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
```
Even storing these in GitHub Secrets is risky — they never expire, and if leaked, an attacker has permanent AWS access.

**Good way — OIDC (what senior engineers do):**

OIDC = OpenID Connect. It's a trust handshake between GitHub and AWS.

```
How it works in plain English:

1. You tell AWS: "Trust GitHub. If a job from MY repo asks for credentials, give them."
2. When your pipeline runs, GitHub gives it a one-time token (like a visitor badge)
3. The pipeline shows that token to AWS
4. AWS checks: "Is this really from that repo? Yes." → gives back temporary credentials
5. Credentials expire in 15 minutes automatically
6. No static keys stored anywhere
```

Think of it like: instead of giving someone a permanent key to your house, you give them a one-day access code that expires automatically.

---

## Architecture Diagram

```
┌──────────────────────────────────────────────────────────┐
│                    YOUR LAPTOP                           │
│   git push origin feature/my-feature                    │
└─────────────────────┬────────────────────────────────────┘
                      │
                      ▼
┌──────────────────────────────────────────────────────────┐
│                  GITHUB REPOSITORY                       │
│                                                          │
│  main ←── PR ←── develop ←── feature/my-feature         │
│                                                          │
│  .github/workflows/                                      │
│    ├── ci.yml          ← runs on every PR                │
│    ├── deploy-dev.yml  ← runs on merge to develop        │
│    ├── deploy-staging.yml                                │
│    └── deploy-prod.yml ← requires manual approval        │
└─────────────────────┬────────────────────────────────────┘
                      │ triggers
                      ▼
┌──────────────────────────────────────────────────────────┐
│              GITHUB ACTIONS RUNNER                       │
│         (a fresh Ubuntu VM spun up by GitHub)            │
│                                                          │
│  1. Checkout code                                        │
│  2. Setup Java 17                                        │
│  3. mvn test                                             │
│  4. SonarQube scan                                       │
│  5. docker build                                         │
│  6. Trivy scan                                           │
│  7. docker push → ECR                                    │
│  8. kubectl apply → EKS                                  │
└─────────────────────┬────────────────────────────────────┘
                      │ deploys to
                      ▼
┌──────────────────────────────────────────────────────────┐
│                      AWS                                 │
│                                                          │
│  ECR (Elastic Container Registry)                        │
│    └── stores your Docker images                         │
│                                                          │
│  EKS (Elastic Kubernetes Service)                        │
│    ├── dev namespace                                     │
│    ├── staging namespace                                 │
│    └── production namespace                              │
│                                                          │
│  IAM Role (OIDC) ← GitHub authenticates here            │
│  Secrets Manager ← stores DB passwords, API keys        │
└──────────────────────────────────────────────────────────┘
```

---

## STEP 1 — Set Up Your GitHub Repository

### What to do:
```bash
# On your laptop
mkdir my-spring-app
cd my-spring-app
git init
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git

# Create the workflows directory
mkdir -p .github/workflows

# Create your first commit
echo "# My App" > README.md
git add .
git commit -m "Initial commit"
git push -u origin main
```

### Create branch structure:
```bash
git checkout -b develop
git push -u origin develop
```

### Protect your branches (do this in GitHub UI):
1. Go to repo → Settings → Branches
2. Add rule for `main`:
   - Require pull request before merging
   - Require status checks to pass (CI must pass)
   - Require 2 approvals
   - Do not allow force pushes
3. Same for `develop` but 1 approval is fine

---

## STEP 2 — Create Your Spring Boot App + Dockerfile

### Dockerfile (multi-stage — smaller and more secure):
```dockerfile
# Stage 1: Build — has Maven and full JDK (big image, only used to compile)
FROM maven:3.9-eclipse-temurin-17 AS builder
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline -B        # cache dependencies as a separate layer
COPY src ./src
RUN mvn package -DskipTests -B

# Stage 2: Runtime — only JRE, no build tools (small and secure)
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# Never run as root inside a container
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

COPY --from=builder /app/target/*.jar app.jar

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Why two stages?**
- Stage 1 image = ~600MB (has Maven, full JDK)
- Stage 2 image = ~180MB (only JRE, no build tools)
- Smaller image = faster pulls, less attack surface

---

## STEP 3 — Set Up AWS Resources

You need 3 things in AWS:
1. **ECR** — to store your Docker images
2. **EKS** — to run your containers
3. **IAM Role with OIDC** — so GitHub can authenticate to AWS

---

### 3A — Create ECR Repository

**Manually (AWS Console):**
1. Go to AWS Console → ECR → Create repository
2. Name: `my-spring-app`
3. Visibility: Private
4. Enable "Scan on push"
5. Click Create

**Via AWS CLI (script):**
```bash
aws ecr create-repository \
  --repository-name my-spring-app \
  --region us-east-1 \
  --image-scanning-configuration scanOnPush=true

# Add lifecycle policy — keep only last 10 images to save storage costs
aws ecr put-lifecycle-policy \
  --repository-name my-spring-app \
  --lifecycle-policy-text '{
    "rules": [{
      "rulePriority": 1,
      "description": "Keep last 10 images",
      "selection": {
        "tagStatus": "any",
        "countType": "imageCountMoreThan",
        "countNumber": 10
      },
      "action": { "type": "expire" }
    }]
  }'
```

**Via Terraform:**
```hcl
# terraform/ecr.tf
resource "aws_ecr_repository" "app" {
  name                 = "my-spring-app"
  image_tag_mutability = "MUTABLE"

  image_scanning_configuration {
    scan_on_push = true
  }
}

resource "aws_ecr_lifecycle_policy" "app" {
  repository = aws_ecr_repository.app.name
  policy = jsonencode({
    rules = [{
      rulePriority = 1
      description  = "Keep last 10 images"
      selection = {
        tagStatus   = "any"
        countType   = "imageCountMoreThan"
        countNumber = 10
      }
      action = { type = "expire" }
    }]
  })
}
```

---

### 3B — Set Up OIDC Trust Between GitHub and AWS

This is the most important step. Do it once, never touch credentials again.

**Manually (AWS Console):**
1. Go to AWS Console → IAM → Identity Providers → Add Provider
2. Provider type: OpenID Connect
3. Provider URL: `https://token.actions.githubusercontent.com`
4. Click "Get thumbprint"
5. Audience: `sts.amazonaws.com`
6. Click Add Provider

Then create the IAM Role:
1. IAM → Roles → Create Role
2. Trusted entity: Web Identity
3. Identity provider: `token.actions.githubusercontent.com`
4. Audience: `sts.amazonaws.com`
5. Add condition: `token.actions.githubusercontent.com:sub` = `repo:YOUR_ORG/YOUR_REPO:*`
6. Attach policies: `AmazonECR_FullAccess`, `AmazonEKSClusterPolicy`
7. Name the role: `github-actions-role`

**Via AWS CLI (script):**
```bash
# Step 1: Create the OIDC provider
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com \
  --thumbprint-list 6938fd4d98bab03faadb97b34396831e3780aea1

# Step 2: Create trust policy file
cat > trust-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::YOUR_ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringLike": {
        "token.actions.githubusercontent.com:sub": "repo:YOUR_ORG/YOUR_REPO:*"
      },
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
      }
    }
  }]
}
EOF

# Step 3: Create the IAM role
aws iam create-role \
  --role-name github-actions-role \
  --assume-role-policy-document file://trust-policy.json

# Step 4: Attach permissions
aws iam attach-role-policy \
  --role-name github-actions-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryPowerUser
```

**Via Terraform:**
```hcl
# terraform/oidc.tf

# Step 1: Register GitHub as a trusted identity provider in AWS
resource "aws_iam_openid_connect_provider" "github" {
  url             = "https://token.actions.githubusercontent.com"
  client_id_list  = ["sts.amazonaws.com"]
  thumbprint_list = ["6938fd4d98bab03faadb97b34396831e3780aea1"]
}

# Step 2: Create IAM role that GitHub Actions can assume
resource "aws_iam_role" "github_actions" {
  name = "github-actions-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        Federated = aws_iam_openid_connect_provider.github.arn
      }
      Action = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringLike = {
          # ONLY your specific repo can use this role — not any GitHub repo
          "token.actions.githubusercontent.com:sub" = "repo:YOUR_ORG/YOUR_REPO:*"
        }
        StringEquals = {
          "token.actions.githubusercontent.com:aud" = "sts.amazonaws.com"
        }
      }
    }]
  })
}

# Step 3: Give the role permission to push/pull from ECR
resource "aws_iam_role_policy_attachment" "ecr" {
  role       = aws_iam_role.github_actions.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryPowerUser"
}
```

---

### 3C — Create EKS Cluster

**Manually (AWS Console):**
1. Go to EKS → Create Cluster
2. Name: `my-app-cluster`
3. Kubernetes version: 1.29
4. Cluster service role: create new or use existing
5. Networking: select your VPC and subnets
6. Click Create (takes ~10 minutes)
7. After cluster is ready → Add Node Group
8. Node type: `t3.medium`, min 2, max 4 nodes

**Via eksctl (easiest script method):**
```bash
# Install eksctl first: brew install eksctl

eksctl create cluster \
  --name my-app-cluster \
  --region us-east-1 \
  --nodegroup-name standard-nodes \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 2 \
  --nodes-max 4 \
  --managed
```

**Via Terraform:**
```hcl
# terraform/eks.tf
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 20.0"

  cluster_name    = "my-app-cluster"
  cluster_version = "1.29"

  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets

  eks_managed_node_groups = {
    default = {
      instance_types = ["t3.medium"]
      min_size       = 2
      max_size       = 4
      desired_size   = 2
    }
  }
}
```

---

## STEP 4 — Configure GitHub Secrets

Go to your repo → Settings → Secrets and variables → Actions → New repository secret

| Secret Name | Value | Why |
|---|---|---|
| `AWS_ROLE_ARN` | `arn:aws:iam::123456789:role/github-actions-role` | OIDC role to assume |
| `AWS_REGION` | `us-east-1` | Your AWS region |
| `ECR_REGISTRY` | `123456789.dkr.ecr.us-east-1.amazonaws.com` | Your ECR URL |
| `EKS_CLUSTER_NAME` | `my-app-cluster` | Your EKS cluster name |
| `SONAR_TOKEN` | from sonarcloud.io | Code quality scanning |
| `SLACK_WEBHOOK_URL` | from Slack app settings | Notifications |

Note: With OIDC you do NOT need `AWS_ACCESS_KEY_ID` or `AWS_SECRET_ACCESS_KEY` — that's the whole point.

---

## STEP 5 — Create GitHub Environments (for Approval Gates)

1. Go to repo → Settings → Environments → New environment
2. Create three environments: `development`, `staging`, `production`
3. For `production`:
   - Enable "Required reviewers" → add yourself
   - This means the pipeline PAUSES and waits for you to click Approve before deploying to prod

---

## STEP 6 — Write the CI Workflow

Create `.github/workflows/ci.yml`:

```yaml
name: CI — Test, Scan, Build

# When does this run?
on:
  pull_request:
    branches: [main, develop]   # runs on every PR
  push:
    branches: [main, develop]   # runs on every push

env:
  AWS_REGION: us-east-1
  ECR_REGISTRY: ${{ secrets.ECR_REGISTRY }}
  ECR_REPOSITORY: my-spring-app
  IMAGE_TAG: ${{ github.sha }}   # use git commit hash as image tag — unique and traceable

jobs:

  # ── JOB 1: Run Tests ──────────────────────────────────────────
  test:
    name: Unit Tests
    runs-on: ubuntu-latest   # GitHub spins up a fresh Ubuntu VM for this job

    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        # This downloads your repo code onto the runner VM

      - name: Set up Java 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: temurin
          cache: maven   # cache Maven dependencies — speeds up from 4min to 30sec

      - name: Run unit tests
        run: mvn test -B

      - name: Upload test report
        if: always()   # upload even if tests fail — so you can see what broke
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: target/surefire-reports/

  # ── JOB 2: Security Scan ──────────────────────────────────────
  security:
    name: Security Scan
    runs-on: ubuntu-latest
    needs: test   # only runs if Job 1 passed

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0   # SonarQube needs full git history

      - uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: temurin
          cache: maven

      - name: SonarQube scan
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        run: |
          mvn sonar:sonar \
            -Dsonar.projectKey=my-spring-app \
            -Dsonar.host.url=https://sonarcloud.io \
            -Dsonar.login=${{ env.SONAR_TOKEN }}

      - name: OWASP dependency vulnerability check
        run: mvn org.owasp:dependency-check-maven:check -B

  # ── JOB 3: Build Docker Image ─────────────────────────────────
  build:
    name: Build & Push Docker Image
    runs-on: ubuntu-latest
    needs: security   # only runs if security scan passed

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: temurin
          cache: maven

      - name: Build JAR
        run: mvn package -DskipTests -B

      # Authenticate to AWS using OIDC — no passwords, no keys
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build Docker image
        run: |
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
          docker tag $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG \
                     $ECR_REGISTRY/$ECR_REPOSITORY:latest

      - name: Scan image for vulnerabilities (Trivy)
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ env.ECR_REGISTRY }}/${{ env.ECR_REPOSITORY }}:${{ env.IMAGE_TAG }}
          severity: CRITICAL,HIGH
          exit-code: '1'   # fail the pipeline if CRITICAL vulnerabilities found

      - name: Push image to ECR
        run: |
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest
```

---

## STEP 7 — Write the Deploy Workflow

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy — Dev → Staging → Production

on:
  push:
    branches: [main]   # triggers only when code merges to main

env:
  AWS_REGION: us-east-1
  ECR_REGISTRY: ${{ secrets.ECR_REGISTRY }}
  ECR_REPOSITORY: my-spring-app
  IMAGE_TAG: ${{ github.sha }}

jobs:

  # ── DEPLOY TO DEV (automatic) ─────────────────────────────────
  deploy-dev:
    name: Deploy to DEV
    runs-on: ubuntu-latest
    environment: development   # uses development-scoped secrets

    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Update kubeconfig
        run: aws eks update-kubeconfig --name ${{ secrets.EKS_CLUSTER_NAME }}
        # This sets up kubectl to talk to your EKS cluster

      - name: Deploy to DEV namespace
        run: |
          kubectl set image deployment/my-spring-app \
            my-spring-app=$ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG \
            -n dev
          kubectl rollout status deployment/my-spring-app -n dev --timeout=5m

      - name: Smoke test — is app alive?
        run: |
          sleep 20
          STATUS=$(curl -s -o /dev/null -w "%{http_code}" \
            http://${{ secrets.DEV_APP_URL }}/actuator/health)
          if [ "$STATUS" != "200" ]; then
            echo "Smoke test failed — rolling back"
            kubectl rollout undo deployment/my-spring-app -n dev
            exit 1
          fi

  # ── DEPLOY TO STAGING (automatic after dev) ───────────────────
  deploy-staging:
    name: Deploy to STAGING
    runs-on: ubuntu-latest
    needs: deploy-dev   # only runs if dev deploy succeeded
    environment: staging

    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Update kubeconfig
        run: aws eks update-kubeconfig --name ${{ secrets.EKS_CLUSTER_NAME }}

      - name: Deploy to STAGING namespace
        run: |
          kubectl set image deployment/my-spring-app \
            my-spring-app=$ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG \
            -n staging
          kubectl rollout status deployment/my-spring-app -n staging --timeout=5m

      - name: Run integration tests against staging
        run: |
          sleep 30
          mvn verify -Pintegration-tests \
            -Dapp.url=http://${{ secrets.STAGING_APP_URL }}

      - name: Notify Slack — staging deployed
        if: success()
        uses: slackapi/slack-github-action@v1.26.0
        with:
          payload: '{"text":"✅ Staging deploy successful — ${{ github.sha }}"}'
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}

  # ── DEPLOY TO PRODUCTION (manual approval required) ───────────
  deploy-prod:
    name: Deploy to PRODUCTION
    runs-on: ubuntu-latest
    needs: deploy-staging
    environment: production   # ← PAUSES HERE — waits for human to approve in GitHub UI

    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Update kubeconfig
        run: aws eks update-kubeconfig --name ${{ secrets.EKS_CLUSTER_NAME }}

      - name: Deploy to PRODUCTION namespace
        run: |
          kubectl set image deployment/my-spring-app \
            my-spring-app=$ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG \
            -n production
          kubectl rollout status deployment/my-spring-app -n production --timeout=10m

      - name: Post-deploy health check
        run: |
          sleep 30
          STATUS=$(curl -s -o /dev/null -w "%{http_code}" \
            https://${{ secrets.PROD_APP_URL }}/actuator/health)
          if [ "$STATUS" != "200" ]; then
            echo "Production health check FAILED — rolling back automatically"
            kubectl rollout undo deployment/my-spring-app -n production
            exit 1
          fi
          echo "Production deploy successful"

      - name: Notify Slack — production deployed
        if: always()
        uses: slackapi/slack-github-action@v1.26.0
        with:
          payload: |
            {
              "text": "${{ job.status == 'success' && '🚀 Production deploy successful' || '🔴 Production deploy FAILED — rolled back' }} — ${{ github.sha }}"
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

---

## STEP 8 — Kubernetes Manifests

Create `k8s/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-spring-app
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-spring-app
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # spin up 1 new pod before killing old ones
      maxUnavailable: 0  # never have less than 3 pods running = zero downtime
  template:
    metadata:
      labels:
        app: my-spring-app
    spec:
      containers:
        - name: my-spring-app
          image: 123456789.dkr.ecr.us-east-1.amazonaws.com/my-spring-app:latest
          ports:
            - containerPort: 8080
          # readinessProbe: "is the app ready to receive traffic?"
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            initialDelaySeconds: 20
            periodSeconds: 5
          # livenessProbe: "is the app still alive? if not, restart it"
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 10
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
---
apiVersion: v1
kind: Service
metadata:
  name: my-spring-app
  namespace: production
spec:
  selector:
    app: my-spring-app
  ports:
    - port: 80
      targetPort: 8080
  type: LoadBalancer
```

---

## STEP 9 — Canary Deployment (Advanced)

A canary deployment sends only 10% of traffic to the new version first. If it looks healthy, roll out to 100%.

**Why?** If your new version has a bug, only 10% of users are affected instead of 100%.

```yaml
# k8s/canary-deployment.yaml

# Stable version — gets 90% of traffic (9 replicas)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-spring-app-stable
spec:
  replicas: 9
  template:
    spec:
      containers:
        - name: my-spring-app
          image: my-app:v1.0   # old version

---
# Canary version — gets 10% of traffic (1 replica)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-spring-app-canary
spec:
  replicas: 1
  template:
    spec:
      containers:
        - name: my-spring-app
          image: my-app:v2.0   # new version
```

In your pipeline, the canary deploy step looks like:

```yaml
- name: Canary deploy — 10% traffic
  run: |
    # Deploy 1 canary pod alongside 9 stable pods
    kubectl set image deployment/my-spring-app-canary \
      my-spring-app=$ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG -n production
    kubectl rollout status deployment/my-spring-app-canary -n production

    # Wait 5 minutes and check error rate
    sleep 300
    ERROR_RATE=$(curl -s "${{ secrets.PROMETHEUS_URL }}/api/v1/query" \
      --data-urlencode 'query=rate(http_requests_total{status=~"5.."}[5m])' \
      | jq '.data.result[0].value[1]')

    if (( $(echo "$ERROR_RATE > 0.01" | bc -l) )); then
      echo "Error rate too high in canary — rolling back"
      kubectl rollout undo deployment/my-spring-app-canary -n production
      exit 1
    fi

    # Canary looks good — promote to full rollout
    kubectl set image deployment/my-spring-app-stable \
      my-spring-app=$ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG -n
test
