# AI-Powered Serverless Application on AWS

[![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform)](https://developer.hashicorp.com/terraform)
[![AWS](https://img.shields.io/badge/Cloud-AWS-232F3E?logo=amazonaws)](https://aws.amazon.com/)
[![CI](https://github.com/AlexiusThomas/ai-serverless-application/actions/workflows/terraform.yml/badge.svg)](https://github.com/AlexiusThomas/ai-serverless-application/actions/workflows/terraform.yml)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## Project Status

**Architecture and Infrastructure Automation Foundation — In Development**

This repository currently contains the Terraform project structure, AWS provider configuration, resource tagging strategy, CI validation workflow, documentation structure, and planned architecture for an AI-powered serverless application.

The application services described below represent the **target architecture** and should not be interpreted as currently deployed resources until their Terraform implementations are added.

---

## Overview

This project explores the design of an **AI-powered serverless application on AWS** using Infrastructure as Code and automated infrastructure validation.

The target architecture combines:

- Amazon API Gateway
- AWS Lambda
- Amazon Bedrock
- Amazon DynamoDB
- Amazon Cognito
- Amazon CloudWatch
- AWS IAM

Terraform is used to manage the infrastructure configuration, while GitHub Actions automatically validates Terraform changes.

### Problem

AI applications require more than access to a foundation model.

A production-oriented solution must also consider:

- API access
- Authentication
- Compute
- Data persistence
- IAM permissions
- Observability
- Failure handling
- Scalability
- Cost
- Repeatable infrastructure deployment

Managing these components manually can create configuration drift and make infrastructure difficult to reproduce.

### Target Solution

The planned architecture uses a serverless request flow:

**User → Cognito → API Gateway → Lambda → Amazon Bedrock**

with DynamoDB providing application data storage and CloudWatch providing operational visibility.

Terraform will define the infrastructure as code, while GitHub Actions provides automated Terraform formatting and validation.

---

## Target Architecture

```text
                         User
                           |
                           v
                    Amazon Cognito
                    Authentication
                           |
                           v
                   Amazon API Gateway
                           |
                           v
                       AWS Lambda
                      /     |      \
                     /      |       \
                    v       v        v
             Amazon Bedrock     DynamoDB
             AI Inference       Data Layer
                    |
                    v
                AI Response


Operational Layer
-----------------

Lambda / API Gateway
        |
        v
 Amazon CloudWatch
 Metrics / Logs
```

![Architecture Diagram](architecture/architecture-diagram.png)

> This diagram represents the target architecture. Individual components should be marked as implemented as their Terraform resources are added.

---

## Current Implementation

The repository currently establishes the engineering foundation for the project.

### Terraform Configuration

The project defines:

- Terraform version requirements
- AWS provider requirements
- Configurable AWS region
- Project/environment variables
- Standard AWS resource tags
- Terraform-managed resource identification

The tagging strategy identifies resources by:

- Project
- Environment
- Management method
- Owner

---

## CI Validation

GitHub Actions automatically validates Terraform changes when relevant files are changed through pushes or pull requests.

The workflow performs:

```bash
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
```

This provides an automated quality gate before future infrastructure changes are deployed.

The CI workflow demonstrates:

**Change → Validate → Correct → Review → Deploy**

rather than making unvalidated infrastructure changes directly.

---

## Planned AWS Services

| Service | Planned Purpose |
|---|---|
| Amazon API Gateway | Provide the application's API entry point |
| AWS Lambda | Execute serverless application logic |
| Amazon Bedrock | Provide generative AI inference |
| Amazon DynamoDB | Store application data |
| Amazon Cognito | Provide user authentication and authorization |
| Amazon CloudWatch | Provide logs, metrics, and operational visibility |
| AWS IAM | Control permissions between AWS services |

---

## Why Serverless?

A serverless architecture is appropriate for this project because the infrastructure can respond to changing request volume without requiring continuously managed application servers.

Potential benefits include:

- Automatic service scaling
- Reduced server-management overhead
- Usage-based pricing
- Managed AWS integrations
- Faster experimentation
- Event-driven architecture

Serverless does not eliminate operational engineering.

The system must still account for:

- Service quotas
- Lambda concurrency
- API throttling
- Downstream dependencies
- IAM failures
- Timeouts
- Retries
- Logging
- Cost
- AI model latency

---

## Planned Request Flow

### 1. Authentication

Amazon Cognito authenticates the user.

### 2. API Request

The client sends an authorized request through Amazon API Gateway.

### 3. Application Processing

API Gateway invokes AWS Lambda.

### 4. AI Inference

Lambda sends the appropriate request to Amazon Bedrock.

### 5. Data Operations

DynamoDB stores or retrieves application data where required.

### 6. Response

Lambda returns the processed response through API Gateway.

### 7. Observability

CloudWatch provides logs and operational metrics for troubleshooting and monitoring.

---

## Reliability and Failure-Mode Analysis

The architecture is designed with the assumption that dependencies can fail.

### Scenario 1: Lambda Failure

**Potential problem:** Application code throws an exception or execution times out.

**Detection:**

CloudWatch logs and Lambda metrics can identify errors, duration increases, and invocation failures.

**Response:**

Investigate:

- Application logs
- Timeout configuration
- Memory allocation
- IAM permissions
- Downstream service latency

**Principle:**

Serverless compute still requires monitoring and operational troubleshooting.

---

### Scenario 2: Bedrock Request Failure

**Potential problem:** The application cannot successfully obtain a model response.

Possible causes include:

- IAM permissions
- Service quotas
- Throttling
- Model configuration
- Request errors
- Downstream service availability

**Response:**

The application should handle failures gracefully rather than assuming every model request succeeds.

Future improvements could include:

- Controlled retries
- Exponential backoff
- Error handling
- Request timeouts
- Fallback behavior

---

### Scenario 3: API Traffic Spike

**Potential problem:** Request volume increases significantly.

The architecture must consider the complete request path:

```text
API Gateway
     |
     v
Lambda
     |
     v
Bedrock
     |
     v
DynamoDB
```

Scaling one component does not guarantee that every downstream dependency can support the same request volume.

Important metrics and limits include:

- API request rate
- Lambda concurrency
- Lambda duration
- Lambda errors
- Bedrock quotas
- DynamoDB capacity/throttling
- End-to-end latency

**Principle:**

Identify the bottleneck instead of assuming every managed service scales without limits.

---

### Scenario 4: DynamoDB Throttling

**Potential problem:** Data requests exceed available throughput or encounter inefficient access patterns.

**Detection:**

CloudWatch metrics can be used to investigate throttling and request behavior.

**Response:**

Review:

- Capacity mode
- Access patterns
- Partition-key design
- Request volume
- Retry behavior

---

### Scenario 5: IAM Permission Failure

**Potential problem:** Lambda cannot invoke Bedrock or access another required AWS service.

**Detection:**

Application or CloudWatch logs report authorization failures.

**Response:**

Review:

- Lambda execution role
- IAM policies
- Resource permissions
- Requested AWS action

Correct the specific permission while maintaining least privilege.

---

## What Happens at 10x Traffic?

A significant traffic increase should be evaluated across the entire architecture.

### API Gateway

Monitor request count, latency, errors, and throttling.

### Lambda

Monitor:

- Invocations
- Errors
- Duration
- Concurrent executions
- Throttles

### Amazon Bedrock

Review model request quotas, latency, throttling, and cost implications.

### DynamoDB

Evaluate request volume, throttling, capacity, and partition behavior.

### CloudWatch

Use metrics and logs to identify which dependency reaches its operational limit first.

The goal is:

**Measure → Identify Bottleneck → Scale or Optimize → Verify**

rather than blindly increasing capacity.

---

## Security Design

### Authentication

Amazon Cognito is planned to prevent unrestricted access to application functionality.

### Least Privilege IAM

Lambda should receive only the permissions required to interact with Bedrock, DynamoDB, CloudWatch, and other required resources.

### Credential Protection

AWS credentials and application secrets must never be committed to the repository.

### API Protection

The API should expose only required operations and use authentication and authorization controls.

### Data Protection

Sensitive application data should be protected both at rest and in transit according to workload requirements.

---

## Observability Strategy

The planned operational workflow is:

```text
Request
   |
   v
API Gateway
   |
   v
Lambda
   |
   +------> CloudWatch Logs
   |
   +------> CloudWatch Metrics
   |
   v
Bedrock / DynamoDB
```

Important signals include:

- Request count
- Error rate
- Latency
- Lambda duration
- Lambda throttles
- Lambda concurrency
- DynamoDB throttling
- Bedrock request failures

Observability should answer three questions:

**What failed?**

**Where did it fail?**

**What changed?**

---

## Infrastructure as Code

Terraform provides a repeatable method for implementing the architecture.

Current configuration can be validated with:

```bash
terraform fmt -check -recursive
terraform validate
```

Before future infrastructure deployment:

```bash
terraform plan
```

should be used to review proposed changes.

After review:

```bash
terraform apply
```

can apply the approved configuration.

---

## Repository Structure

```text
.
├── .github/
│   └── workflows/
│       └── terraform.yml
├── architecture/
├── docs/
├── images/
├── scripts/
├── src/
├── tests/
├── terraform/
│   ├── environments/
│   │   └── dev/
│   │       ├── main.tf
│   │       ├── outputs.tf
│   │       ├── terraform.tfvars.example
│   │       └── variables.tf
│   └── modules/
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── Makefile
├── README.md
└── SECURITY.md
```

---

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/AlexiusThomas/ai-serverless-application.git
cd ai-serverless-application
```

### Navigate to Terraform

```bash
cd terraform/environments/dev
```

### Verify AWS Identity

```bash
aws sts get-caller-identity
```

### Initialize Terraform

```bash
terraform init
```

### Format and Validate

```bash
terraform fmt -check -recursive
terraform validate
```

### Review Infrastructure Changes

As resources are implemented:

```bash
terraform plan
```

Review the plan before applying infrastructure changes.

---

## Operational Troubleshooting Approach

When the application is fully implemented, failures should be investigated systematically.

### 1. Confirm

Identify the user-visible symptom.

### 2. Observe

Review CloudWatch metrics and logs.

### 3. Trace the Request Path

```text
Client
  ↓
Cognito
  ↓
API Gateway
  ↓
Lambda
  ↓
Bedrock / DynamoDB
```

### 4. Isolate

Determine which component is failing.

### 5. Investigate

Check configuration, IAM permissions, logs, metrics, quotas, and dependencies.

### 6. Remediate

Correct the root cause.

### 7. Verify

Confirm successful requests and normal operational metrics.

**Detect → Investigate → Isolate → Remediate → Verify**

---

## Cost Considerations

A serverless and generative AI architecture still requires cost controls.

Important considerations include:

- Bedrock inference usage
- Lambda invocation and execution duration
- API Gateway requests
- DynamoDB requests and storage
- CloudWatch log ingestion and retention

Development environments should avoid unnecessary requests and resources.

Cost should be considered alongside reliability and performance when selecting architecture patterns.

---

## Lessons Learned

Designing this project reinforces several cloud engineering principles:

- Serverless does not mean operations-free.
- Managed services still have quotas and failure modes.
- AI inference becomes another dependency in the application request path.
- IAM permissions should be designed intentionally.
- Observability must be considered during architecture design.
- Infrastructure changes should be validated before deployment.
- Scaling requires evaluating every dependency, not just compute.
- Cost is an architectural consideration for generative AI workloads.

---

## Implementation Roadmap

- [x] Establish repository structure
- [x] Configure Terraform AWS provider
- [x] Add standardized resource tagging
- [x] Implement GitHub Actions Terraform validation
- [ ] Implement API Gateway
- [ ] Implement Lambda
- [ ] Integrate Amazon Bedrock
- [ ] Implement DynamoDB
- [ ] Implement Cognito
- [ ] Add CloudWatch logging and alarms
- [ ] Add application source code
- [ ] Add automated tests
- [ ] Perform end-to-end deployment validation
- [ ] Add operational failure testing

---

## What This Project Demonstrates

At its current stage, this repository demonstrates:

**Architecture Planning → Infrastructure Foundation → Automated Validation**

As implementation progresses, the target engineering lifecycle is:

**Build → Validate → Deploy → Observe → Troubleshoot → Scale → Improve**

The goal is to build an AI application that is not only functional, but also secure, observable, scalable, and operationally supportable.

---

## Documentation

- [Architecture Notes](docs/architecture.md)
- [Deployment Guide](docs/deployment.md)
- [Troubleshooting Guide](docs/troubleshooting.md)

## Author

**Alexius Thomas**

- GitHub: AlexiusThomas
- LinkedIn: Alexius Victoria

## License

This project is licensed under the MIT License.
````
