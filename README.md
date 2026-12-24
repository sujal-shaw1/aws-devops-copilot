# AWS DevOps Copilot

AI-powered AWS DevOps copilot — Python agents on AWS SAM (serverless backend) to automate, monitor, and troubleshoot cloud operations.

> **Status:** Backend only. This repository contains the serverless backend (AWS SAM template, Python agents, and docs) in `aws-devops-copilot.zip`. A frontend is planned as a separate project, so GitHub Pages is not enabled yet.

## Why use this?

Day-to-day AWS operations mean jumping between consoles, logs, metrics, and runbooks to answer simple questions and fix recurring issues. AWS DevOps Copilot brings that work into one automated, agent-driven backend: ask for help, and specialized Python agents inspect your AWS environment, explain what they find, and suggest or carry out the next step — instead of you stitching together CLI commands and dashboards by hand.

## Benefits

- **Faster troubleshooting** — agents gather logs, metrics, and resource state in one pass, cutting time spent hunting across services.
- **Less toil** — repetitive checks and routine operations are automated instead of done manually.
- **Serverless and low-cost** — built on AWS SAM / Lambda, so it scales on demand and you pay only when it runs; no servers to patch or keep idle.
- **Infrastructure as code** — the whole backend is defined in a SAM template, so deployments are repeatable, reviewable, and version-controlled.
- **Extensible agents** — add a new Python agent for a new service or workflow without reworking the core.
- **Safer operations** — consistent, auditable agent actions instead of ad-hoc console clicks.

## Architecture

```text
User / client (frontend: separate project)
        |
        v
API entry point (defined in the SAM template)
        |
        v
Python agents (AWS Lambda functions)
   |            |             |
   v            v             v
AWS service   Logs and      Docs /
APIs          metrics       runbooks
```

- **AWS SAM template** — defines the serverless backend (Lambda functions, API, IAM roles, and related resources) as infrastructure as code.
- **Python agents** — focused Lambda functions, each handling a DevOps task or AWS service area.
- **Docs** — project documentation included in the zip.
- **Frontend** — not included in this package; it will live in a separate project and call this backend's API.

## Demo / getting started

1. Download and unzip `aws-devops-copilot.zip` from this repository.
2. Read the README and docs inside the zip for project-specific details.
3. Install the AWS SAM CLI and configure AWS credentials (`aws configure`).
4. From the unzipped folder, build and deploy:

   ```bash
   sam build
   sam deploy --guided
   ```

5. Invoke the deployed API / agents using the endpoints and examples in the included docs, and watch results in the AWS Lambda / CloudWatch consoles.

> Tip: deploy to a sandbox AWS account first, and review the IAM permissions in the SAM template before using it in production.

## Repository contents

- `aws-devops-copilot.zip` — the backend package: README, docs, SAM template, and Python agents.
- `README.md` — this file.

## Roadmap

- [ ] Extract the zip contents into the repository tree
- [ ] Frontend (separate project) + GitHub Pages demo
- [ ] More agents and integrations
