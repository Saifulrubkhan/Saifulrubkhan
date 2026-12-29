<a href="https://khansaiful.com">
  <img src="assets/banner.svg" width="100%" alt="Saiful Rub, DevOps Engineer and AWS Solutions Architect in Edmonton, Canada. Open to work. The diagram shows how khansaiful.com runs on AWS.">
</a>

<p align="center">
  <a href="https://khansaiful.com"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Flqwo3tc3q5.execute-api.us-east-1.amazonaws.com%2Fprod%2Fapi%2Fvisitor&query=%24.views&label=visits%20to%20my%20site&color=146c43&labelColor=0b1f3a&style=for-the-badge" alt="Live visit count of khansaiful.com"></a>
  <a href="https://github.com/Saifulrubkhan/Saiful_CloudResumeWebsite/commits/main"><img src="https://img.shields.io/github/last-commit/Saifulrubkhan/Saiful_CloudResumeWebsite/main?label=last%20update&color=8c1d3f&labelColor=0b1f3a&style=for-the-badge" alt="When khansaiful.com was last updated"></a>
</p>

<p align="center">
  <b><a href="https://khansaiful.com">Website</a></b> &nbsp;·&nbsp;
  <b><a href="https://khansaiful.com/resume.html">Resume</a></b> &nbsp;·&nbsp;
  <b><a href="https://www.linkedin.com/in/saiful-rub-29810426b/">LinkedIn</a></b> &nbsp;·&nbsp;
  <b><a href="https://khansaiful.com/#footer">Contact me</a></b>
</p>

## Hi, I'm Saiful 👋

I design cloud platforms, automate how they ship, and keep them running in production. I care most about security, cost, and leaving behind systems the next team can operate.

**The visit number above is real.** It comes from a Lambda function and a DynamoDB table I built for [khansaiful.com](https://khansaiful.com), the site drawn in the banner.

I'm open to **Solutions Architect**, **Senior DevOps / SRE** and cloud engineering roles.

## What I changed at Wood Mackenzie

| 70% | 5,500 | 85% | 12 |
|:---:|:---:|:---:|:---:|
| lower source control tooling cost | repositories moved to GitHub Cloud | faster onboarding for new services | engineers led across North America and India |

The problem, the approach and the outcome for each project are [on my site](https://khansaiful.com/#work).

## Projects you can open

<table>
<tr>
<td width="50%">
  <a href="https://khansaiful.com/aws_employee_management.html"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/employee-dark.svg">
    <img src="assets/employee-light.svg" width="100%" alt="Employee app architecture: CloudFront and S3 serve the app, Cognito signs users in, and API Gateway calls five Lambda functions backed by DynamoDB">
  </picture></a>
</td>
<td width="50%">
  <h3>AWS Employee Management</h3>
  A serverless app with real sign-in: Cognito, API Gateway, five Lambda functions and DynamoDB, with alarms when something breaks.<br><br>
  <a href="https://khansaiful.com/aws_employee_management.html"><b>How it works</b></a> &nbsp;·&nbsp; <a href="https://github.com/Saifulrubkhan/aws_employee_management_project"><b>Code</b></a>
</td>
</tr>
<tr>
<td>
  <a href="https://khansaiful.com/aws_serverless_crud.html"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/crud-dark.svg">
    <img src="assets/crud-light.svg" width="100%" alt="Serverless CRUD architecture: API Gateway calls Lambda, which uses DynamoDB and logs to CloudWatch, all provisioned by Terraform from GitHub Actions">
  </picture></a>
</td>
<td>
  <h3>Serverless CRUD with Terraform</h3>
  A complete API where every AWS resource is written as code. Push to GitHub, and Terraform builds it.<br><br>
  <a href="https://khansaiful.com/aws_serverless_crud.html"><b>How it works</b></a> &nbsp;·&nbsp; <a href="https://github.com/Saifulrubkhan/aws-serverless-crud-terraform-tuned"><b>Code</b></a>
</td>
</tr>
<tr>
<td>
  <a href="https://khansaiful.com/s3_security_challenge.html"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/s3-dark.svg">
    <img src="assets/s3-light.svg" width="100%" alt="S3 security result: public and CloudShell requests are refused, and only the Lambda role can read the encrypted bucket over HTTPS">
  </picture></a>
</td>
<td>
  <h3>S3 Security Challenge</h3>
  I took a deliberately vulnerable bucket and locked it down. Public requests now stop at the door, and only one least-privilege role gets in.<br><br>
  <a href="https://khansaiful.com/s3_security_challenge.html"><b>How it works</b></a>
</td>
</tr>
</table>

**Also:** [Multi-Region AWS deployment](https://nextwork.ai/radiant_cyan_daring_clementine/docs/596362ad-0e33-40be-95a1-8f2b201dd44e), with traffic distribution and failover across regions.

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

## Toolbox

| | |
|---|---|
| **Cloud** | AWS, Azure, Google Cloud |
| **Platform** | Kubernetes, Docker, Linux |
| **Infrastructure as code** | Terraform, Ansible |
| **CI/CD and quality** | GitHub Actions, Jenkins, SonarQube, JFrog Artifactory |
| **Observability** | Prometheus, CloudWatch |
| **Languages** | Python, Java |

**Certified:** AWS Cloud Practitioner, AWS AI Practitioner, KCNA, CCNA<br>
**Studying for:** AWS Solutions Architect – Associate and Professional, CKA

## Let's talk

Need someone who can design it, automate it and keep it running? **[Send me a message](https://khansaiful.com/#footer)**, connect on **[LinkedIn](https://www.linkedin.com/in/saiful-rub-29810426b/)**, or **[email me](mailto:rubsaiful@gmail.com)**.

*Build once. Operate safely. Improve continuously.*
