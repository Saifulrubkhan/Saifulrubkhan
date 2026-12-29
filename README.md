<a href="https://khansaiful.com">
<picture>
  <source media="(max-width: 600px)" srcset="assets/platform-banner-phone.svg">
  <img src="assets/platform-banner.svg" width="100%" alt="Saiful Rub, DevOps Engineer and AWS Solutions Architect in Edmonton, Canada. Open to work. The picture shows a cloud platform in four layers: edge, compute, data, and the code that builds all of it.">
</picture>
</a>

<p align="center">
  <a href="https://khansaiful.com"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Flqwo3tc3q5.execute-api.us-east-1.amazonaws.com%2Fprod%2Fapi%2Fvisitor&query=%24.views&label=visits%20to%20my%20site&color=146c43&labelColor=0b1f3a&style=for-the-badge" alt="Live visit count of khansaiful.com"></a>
  <a href="https://github.com/Saifulrubkhan/Saiful_CloudResumeWebsite/commits/main"><img src="https://img.shields.io/github/last-commit/Saifulrubkhan/Saiful_CloudResumeWebsite/main?label=last%20update&color=8c1d3f&labelColor=0b1f3a&style=for-the-badge" alt="When khansaiful.com was last updated"></a>
  <a href="https://github.com/Saifulrubkhan/Saiful_CloudResumeWebsite/actions"><img src="https://img.shields.io/github/actions/workflow/status/Saifulrubkhan/Saiful_CloudResumeWebsite/deploy.yml?branch=main&label=deploy&labelColor=0b1f3a&style=for-the-badge" alt="Result of the latest khansaiful.com deployment"></a>
</p>

<p align="center">
  <b><a href="https://khansaiful.com">Website</a></b> &nbsp;·&nbsp;
  <b><a href="https://khansaiful.com/resume.html">Resume</a></b> &nbsp;·&nbsp;
  <b><a href="https://www.linkedin.com/in/saiful-rub-29810426b/">LinkedIn</a></b> &nbsp;·&nbsp;
  <b><a href="https://khansaiful.com/#footer">Contact me</a></b>
</p>

I design cloud platforms, automate how they ship, and keep them running in production. I care most about security, cost, and leaving behind systems the next team can operate.

**The visit number above is real.** It comes from a Lambda function and a DynamoDB table I built for [khansaiful.com](https://khansaiful.com).

I'm open to **Solutions Architect**, **Senior DevOps / SRE** and cloud engineering roles.

## What I changed at Wood Mackenzie

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/results-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/results-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/results-dark.svg">
  <img src="assets/results-light.svg" width="100%" alt="Before and after at Wood Mackenzie. Wait for a Jenkins build: 90%+ shorter. Source control tooling cost: 70% lower. Artifact management cost: 50% lower. Cloud cost on my last project: 50% lower. Jenkins compute cost: about 35% lower. Server cost, monolith to serverless: 30% lower.">
</picture>

I also moved **5,500 repositories** to GitHub Cloud, made onboarding for new services **85% faster**, cut Jenkins recovery from **days to under 30 minutes**, and led **12 engineers** across North America and India. [See how, on my site](https://khansaiful.com/#work).

## How I ship

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/pipeline-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/pipeline-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg">
  <img src="assets/pipeline-light.svg" width="100%" alt="Six stages and the tools for each. Code: Git, GitHub, Python. Build: GitHub Actions, Jenkins, Docker. Secure: SonarCloud, JFrog Xray, OIDC. Release: Terraform, Octopus Deploy, Helm. Run: Kubernetes, AWS Lambda, Amazon ECS. Observe: Prometheus, Grafana, CloudWatch.">
</picture>

<details>
<summary><b>Every tool I work with</b></summary>
<br>

| Area | Tools |
|---|---|
| **Cloud** | AWS, Microsoft Azure, Google Cloud |
| **Containers** | Kubernetes, Docker, Amazon ECS and EKS, Fargate, Helm, OpenShift |
| **Infrastructure as code** | Terraform, CloudFormation, AWS CDK, Ansible |
| **CI/CD** | GitHub Actions, Jenkins, GitLab CI, AWS CodePipeline, Octopus Deploy |
| **Security and quality** | OIDC federation, AWS KMS, Secrets Manager, Security Hub, AWS WAF, JFrog Xray, SonarCloud |
| **Observability** | Prometheus, Grafana, CloudWatch, ELK Stack, Splunk |
| **AI platforms** | Amazon Bedrock, MLflow, vLLM |
| **Data** | DynamoDB, RDS, PostgreSQL, MySQL, MongoDB |
| **Languages** | Python, Java |
</details>

<details>
<summary><b>How khansaiful.com deploys without storing any AWS keys</b></summary>
<br>

GitHub Actions uses **OIDC federation** instead of long-lived access keys kept in GitHub secrets.

```mermaid
flowchart LR
  push["Push to main"] --> gha["GitHub Actions"]
  gha --> token["Short-lived<br/>OIDC token"]
  token --> role["IAM role<br/>trusted for this repo"]
  role --> temp["Temporary<br/>AWS credentials"]
  temp --> s3["S3 sync"]
  temp --> cf["CloudFront<br/>invalidation"]
```

| Piece | What it does |
|---|---|
| **GitHub OIDC** | The workflow asks for `id-token: write`, and GitHub issues a short-lived token for that job |
| **IAM identity provider** | Trusts `token.actions.githubusercontent.com` |
| **IAM deploy role** | Its trust policy decides which repository can use it |
| **`configure-aws-credentials`** | Exchanges the token for temporary credentials with `AssumeRoleWithWebIdentity` |

The credentials expire on their own, so there is no standing key to leak. [Read the full guide with screenshots](https://khansaiful.com/github.html).
</details>

## Projects you can open

### AWS Employee Management

<a href="https://khansaiful.com/aws_employee_management.html">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/employee-dark.svg">
  <img src="assets/employee-light.svg" align="right" width="430" alt="Employee app architecture: CloudFront and S3 serve the app, Cognito signs users in, and API Gateway calls five Lambda functions backed by DynamoDB">
</picture>
</a>

A serverless app with real sign-in: Cognito, API Gateway, five Lambda functions and DynamoDB, with alarms when something breaks.

**[How it works](https://khansaiful.com/aws_employee_management.html)** &nbsp;·&nbsp; **[Code](https://github.com/Saifulrubkhan/aws_employee_management_project)**

<br clear="all">

### Serverless CRUD with Terraform

<a href="https://khansaiful.com/aws_serverless_crud.html">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/crud-dark.svg">
  <img src="assets/crud-light.svg" align="right" width="430" alt="Serverless CRUD architecture: API Gateway calls Lambda, which uses DynamoDB and logs to CloudWatch, all provisioned by Terraform from GitHub Actions">
</picture>
</a>

A complete API where every AWS resource is written as code. Push to GitHub, and Terraform builds it.

**[How it works](https://khansaiful.com/aws_serverless_crud.html)** &nbsp;·&nbsp; **[Code](https://github.com/Saifulrubkhan/aws-serverless-crud-terraform-tuned)**

<br clear="all">

### S3 Security Challenge

<a href="https://khansaiful.com/s3_security_challenge.html">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/s3-dark.svg">
  <img src="assets/s3-light.svg" align="right" width="430" alt="S3 security result: public and CloudShell requests are refused, and only the Lambda role can read the encrypted bucket over HTTPS">
</picture>
</a>

I took a deliberately vulnerable bucket and locked it down. Public requests now stop at the door, and only one least-privilege role gets in.

**[How it works](https://khansaiful.com/s3_security_challenge.html)**

<br clear="all">

**Also:** [Multi-Region AWS deployment](https://nextwork.ai/radiant_cyan_daring_clementine/docs/596362ad-0e33-40be-95a1-8f2b201dd44e), with traffic distribution and failover across regions.

## Certifications

**Earned:** AWS Cloud Practitioner, AWS AI Practitioner, KCNA, CCNA<br>
**Studying for:** AWS Solutions Architect – Associate and Professional, CKA

## Let's talk

Need someone who can design it, automate it and keep it running? **[Send me a message](https://khansaiful.com/#footer)**, connect on **[LinkedIn](https://www.linkedin.com/in/saiful-rub-29810426b/)**, or **[email me](mailto:srub443@gmail.com)**.

*Build once. Operate safely. Improve continuously.*
