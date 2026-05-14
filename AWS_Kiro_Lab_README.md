# AWS SimuLearn: AI-Assisted Development with Kiro 🚀

> **Course:** AWS SimuLearn — AI-Assisted Development with Kiro  
> **Platform:** [AWS Skill Builder](https://skillbuilder.aws/learn/QEEKMRVUX4/aws-simullearn-aiassisted-development-with-kiro/ZH91AZUHBM)  
> **Completed by:** Adithya Tej BM  
> **Date:** May 13, 2026  
> **Level:** Fundamental | **Domain:** Developing | **Access:** Free

---

## 📋 Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Setup & Deployment](#setup--deployment)
- [Prompts Used](#prompts-used)
- [DIY — SNS Integration](#diy--sns-integration)
- [How the Game Works](#how-the-game-works)
- [AWS Services Used](#aws-services-used)
- [Screenshots](#screenshots)
- [Troubleshooting](#troubleshooting)
- [Completion](#completion)

---

## Overview

This lab uses **Kiro**, an agentic AI development IDE, to build, deploy, and extend a **Math Quest web application** hosted on AWS. Through natural language prompts, Kiro autonomously generates CloudFormation templates, writes backend Python code, fixes security configurations, and integrates AWS SNS email notifications — all within a live AWS environment.

The lab is split into three phases:

| Phase | Description |
|-------|-------------|
| **Learn** | Review the solution architecture (8 steps) |
| **Practice** | Build the app step-by-step using guided Kiro prompts |
| **DIY** | Independently extend the app with SNS email notifications |

---

## Problem Statement

**AnyCompany Gaming** faced:
- Development backlog growing **35% per quarter**
- Nearly **half of new hires** from non-traditional backgrounds (game design, QA)
- Basic game prototypes taking **2–3 weeks** to build
- Junior developers spending more time **debugging than writing logic**

**Goal:** Evaluate whether Kiro (agentic AI) can help the full team build, troubleshoot, and deploy games faster — with minimal AWS expertise.

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                Virtual Private Cloud                 │
│  ┌──────────────────────────────────────────────┐   │
│  │              Security Group                   │   │
│  │   ┌──────────┐    ┌─────────────────────┐    │   │
│  │   │  Kiro    │───▶│  CloudFormation      │    │   │
│  │   │  IDE     │    │  Template            │    │   │
│  │   └──────────┘    └─────────────────────┘    │   │
│  │        │                    │                 │   │
│  │        ▼                    ▼                 │   │
│  │   ┌──────────┐    ┌─────────────────────┐    │   │
│  │   │ AWS CLI  │    │  EC2 Instance        │    │   │
│  │   │ (MCP)    │    │  (Math Quest App)    │    │   │
│  │   └──────────┘    └─────────────────────┘    │   │
│  └──────────────────────────┬───────────────────┘   │
└─────────────────────────────┼───────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
       ┌────────────┐  ┌────────────┐  ┌───────────┐
       │  Amazon S3 │  │ Amazon SNS │  │  Players  │
       │  (Answers) │  │  (Email)   │  │  (Email)  │
       └────────────┘  └────────────┘  └───────────┘
```

**Components:**
- **EC2 (t3.small)** — Hosts the Math Quest web app via Apache CGI
- **Amazon S3** — Stores player answers as JSON under `answers/` prefix
- **Amazon SNS** — Sends milestone email notifications (Level 4 & Level 8)
- **CloudFormation** — Automates full infrastructure provisioning
- **Kiro + MCP** — Agentic AI IDE that orchestrates all AWS operations
- **IAM Instance Profile** — `GameInstanceProfile` granting EC2 access to S3 and SNS

---

## Project Structure

```
KiroProject/
├── .vscode/
│   └── settings.json          # VS Code / Kiro IDE settings
├── math-quest.yaml            # CloudFormation template (main IaC file)
├── submit.py                  # Python CGI backend for the game
└── mcp.json                   # Kiro MCP config for AWS CLI tool calls
```

### Key Files

#### `math-quest.yaml`
CloudFormation template defining:
- `MathQuestTopic` — `AWS::SNS::Topic` (TopicName: `MathQuestMilestones`)
- `MathQuestInstanceV3` — `AWS::EC2::Instance` (t3.small, Apache + CGI)
- Security Group with ports 22, 80, 443
- IAM Instance Profile (`GameInstanceProfile`)
- UserData bootstrap script (fetches `submit.py` from S3 at boot)

#### `submit.py`
Python CGI script (~9 KB) that:
- Reads POST body with `sys.stdin.buffer.read()`
- Sanitizes usernames for use as S3 key names
- Stores answers in S3: `answers/{username}/{timestamp}.json`
- Publishes SNS notifications at **Level 4** (halfway) and **Level 8** (complete)
- Uses `subprocess.run(["/usr/bin/aws", ...])` for all AWS CLI calls
- Enables CGI via `/etc/httpd/conf.d/cgi.conf` drop-in (not `httpd.conf`)

#### `mcp.json`
Kiro MCP server configuration enabling:
- Direct `call_aws` tool invocations from within the IDE
- AWS resource provisioning without leaving the Kiro chat interface

---

## Prerequisites

- AWS account with lab access via [AWS Skill Builder](https://skillbuilder.aws)
- Access to AWS Fleet Manager Remote Desktop (provided by the lab)
- Kiro IDE installed (installer available in the S3 resource bucket)
- A valid email address for SNS subscription confirmation

---

## Setup & Deployment

### 1. Connect to the Lab Environment
```
AWS Console → Systems Manager → Fleet Manager → Remote Desktop
Node: i-0fc701af9680a2909 (or your lab instance ID)
```

### 2. Open Kiro IDE
- Launch **Kiro** from the desktop shortcut
- Sign in via Google / GitHub / AWS Builder ID

### 3. Open the Project
```
File → Open Folder → C:\Users\Administrator\Documents\KiroProject
```

### 4. Deploy via CloudFormation (Prompt 2)
In the Kiro chat, use Prompt 2 from `prompts.txt`:
```
Create a stack from the template. Give the stack the name math-quest (lowercase).
Use your existing IAM role to accomplish the task and use the existing S3 bucket
that has resource-bucket in the name. Use the create-stack command with the
template URL.
```

### 5. Verify Deployment
```bash
# Get the web app URL from CloudFormation outputs
aws cloudformation describe-stacks \
  --stack-name math-quest \
  --query "Stacks[0].Outputs" \
  --region us-east-1
```

Open the URL in your browser — the Math Quest game should be live.

---

## Prompts Used

### Prompt 1 — Learn Phase
Review the architecture diagram in SimuLearn (8 steps covering EC2, S3, SNS, CloudFormation).

### Prompt 2 — Create Stack
```
Create a stack from the template. Give the stack the name math-quest (lowercase).
Use your existing IAM role and the existing S3 bucket with resource-bucket in the
name. Use the create-stack command with the template URL.
```

### Prompt 3 — Backend Development
```
When a player submits an answer, store it as JSON in the S3 bucket directly under
an answers/ prefix. Record the user's name, answer, timestamp, level (integer),
and whether it was correct. Replace the EC2 instance ID so a new instance is
created with updated UserData. Associate the existing GameInstanceProfile instance
profile with the instance. Use a Python CGI script (.py), not bash. Enable CGI
with a drop-in file at /etc/httpd/conf.d/cgi.conf. Handle spaces in usernames by
sanitizing them for use in S3 key names. Do not use Fn::Sub on the UserData block
if it contains bash variables using ${} syntax.
```

### DIY Prompt — SNS Notifications
```
Add SNS notifications that trigger when a student completes problem 4 (halfway
milestone) and when they complete all 8 problems. Include the student's name,
completion time, and number of attempts in the notification. At the beginning of
the game, ask for players' email address. Use email addresses to subscribe players
to the SNS topic. After collecting an email address, the next screen should tell
players to check for a confirmation email. To stay below the 16 KB UserData size
limitation, minify the code.
```

---

## DIY — SNS Integration

The DIY phase adds email notifications to the game via **Amazon SNS**.

### What Was Built
- **SNS Topic:** `MathQuestMilestones` (ARN: `arn:aws:sns:us-east-1:<account-id>:MathQuestMilestones`)
- **Registration screen** collects player name + email at game start
- **Email subscription** created automatically via `notify.py` CGI script
- **Confirmation screen** tells players to check inbox before playing
- **Milestone notifications** fire at Level 4 and Level 8 with:
  - Player name
  - Elapsed time
  - Number of attempts

### Notification Flow
```
Player enters email → SNS Subscribe → Confirmation email sent
      ↓
Player confirms subscription → Plays game
      ↓
Level 4 complete → SNS Publish (halfway notification)
      ↓
Level 8 complete → SNS Publish (completion notification)
```

### Important Notes
- SNS subscription **must be confirmed** before validation passes
- Subscription is created by Kiro via MCP tool (manual console subscription is blocked by lab IAM policy)
- SNS notifications can take **up to 5 minutes** to arrive

---

## How the Game Works

The Math Quest game presents **8 progressive math questions**:

| Level | Question | Answer |
|-------|----------|--------|
| 1 | What is 15 + 27? | 42 |
| 2 | What is 8 × 9? | 72 |
| 3 | What is 144 / 12? | 12 |
| 4 | What is 17% of 200? | 34 |
| 5 | What is 2 to the power of 5? | 32 |
| 6 | What is 2 to the power of 5? | 32 |
| 7 | What is 18% of 250? | 45 |
| 8 | What is (8 ? 9) + (15 - 7) ? 3? | 96 |

Each answer is stored in S3 as JSON:
```json
{
  "username": "adithya",
  "answer": "12",
  "timestamp": "2026-05-13T10:58:00Z",
  "level": 3,
  "correct": true
}
```

---

## AWS Services Used

| Service | Usage |
|---------|-------|
| **Amazon EC2** | Hosts the Math Quest web app (t3.small, Apache CGI) |
| **Amazon S3** | Stores CloudFormation template, submit.py, and player answers |
| **Amazon SNS** | Sends milestone email notifications to subscribed players |
| **AWS CloudFormation** | Provisions all infrastructure from math-quest.yaml |
| **AWS IAM** | GameInstanceProfile grants EC2 access to S3 and SNS |
| **Amazon VPC** | Network isolation with security group (ports 22, 80, 443) |
| **AWS Systems Manager** | Fleet Manager for Remote Desktop access to the EC2 instance |
| **Kiro IDE** | Agentic AI IDE that generates code and provisions AWS resources |

---

## Troubleshooting

### ❌ "Provided SNS Topic is not valid"
- Enter only the topic **name** (`MathQuestMilestones`), not the full ARN
- Verify the topic exists: `aws sns list-topics --region us-east-1`

### ❌ "SNS topic does not have a confirmed email subscription"
- Check your email inbox for a confirmation email from `no-reply@sns.amazonaws.com`
- Check the **Spam/Junk** folder
- Re-subscribe via Kiro: *"Subscribe my email to the MathQuestMilestones SNS topic"*

### ❌ "AuthorizationError: not authorized to perform SNS:Subscribe"
- Do **not** subscribe manually via the AWS Console — the lab IAM role blocks this
- Use Kiro to create the subscription; Kiro uses elevated permissions via MCP

### ❌ Game URL not accessible
- Security group may be missing port 80 inbound rule
- Ask Kiro: *"Add an inbound rule for TCP port 80 to the security group"*

### ❌ UserData too large (>16 KB)
- Ask Kiro to minify the Python script before embedding in UserData
- Or store the script in S3 and fetch it at boot (the recommended approach)

---

## Completion

✅ **Assignment validated successfully on May 13, 2026**

- SNS Topic `MathQuestMilestones` created via Kiro
- Email `adithyatej2002@gmail.com` subscribed and confirmed
- Math Quest game completed — 8/8 questions answered correctly
- Player answers stored in S3 under `answers/` prefix
- Milestone SNS notifications received at Level 4 and Level 8

**Certificate:** AWS SimuLearn: AI-Assisted Development with Kiro  
**Awarded to:** Adithya Tej BM  
**Signed by:** Michelle Vaz, Director — AWS Training & Certification

---

## 📎 References

- [AWS SimuLearn Course](https://skillbuilder.aws/learn/QEEKMRVUX4/aws-simullearn-aiassisted-development-with-kiro/ZH91AZUHBM)
- [Amazon SNS Documentation](https://docs.aws.amazon.com/managedservices/latest/ctref/management-changes-ct-reference-emails.html)
- [AWS CloudFormation User Guide](https://docs.aws.amazon.com/cloudformation/)
- [Kiro IDE](https://app.kiro.dev)
- [AWS EC2 Overview](https://aws.amazon.com/ec2/)

---

*Generated as part of CWSActivity-2 | II SEM MCA (25-27)*
