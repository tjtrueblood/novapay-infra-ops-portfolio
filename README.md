# NovaPay: AI-Agent-Driven Infrastructure Assessment on AWS

**Role:** Infrastructure & Operations Engineer · **Stack:** AWS · Claude Code · AI agents · AWS Systems Manager · CloudWatch · Linux · Git/GitHub

![Solution architecture](architecture.png)

## The problem

NovaPay is a fictional payments company, but its platform runs in my own AWS account, so the resources and commands are real. It has a serverless app (CloudFront, API Gateway, Lambda, DynamoDB, S3) and one legacy EC2 server that pays a merchant every evening. The previous admin was gone and had left no documentation or inventory. The request from the head of infrastructure was "Tell me what we have."

## What I did

- Directed two AI agents in Claude Code, each defined as a file in `.claude/agents/`, with shared rules in `CLAUDE.md`: look first, never print a secret, and plan before acting.
- Had `infra-engineer` inspect the legacy server through AWS Systems Manager Run Command, with no SSH keys or passwords, and read the serverless side through the AWS CLI.
- Reviewed each plan before approving it, and declined two requests to change the live payout schedule during the assessment.
- Had a second agent, `security-reviewer`, which has no write or edit tools, review the runbook.

The project was designed for a hosted cloud computer. I ran it on my Windows PC and closed a gap that came with that, since the command guard didn't cover Claude Code's PowerShell tool.

## Results

Five findings, each matched to a row on the platform's status page:

| # | Finding | Evidence | Impact |
|---|---|---|---|
| 1 | Disk 93% full, with one debug log taking 5.5 GB of 8 GB | `df -h` and `find` through SSM | A full disk could stop the payouts |
| 2 | The same payouts script scheduled twice | Two files in `/etc/cron.d`, the cron journal, and DynamoDB records | One merchant paid twice on 14 evenings, $3,730.66 too much |
| 3 | SSH and an old admin page open to the internet, the page with a default login | Security group rules, `ss -tlnp`, and a `401` from outside AWS | Only a default login protects the admin page |
| 4 | No usable backup | Empty S3 bucket, no backup runs in the journal, and seven old files that fail `tar` | Nothing on the server can be restored |
| 5 | No alarm on the API, and no alarm that notifies a person | CloudWatch alarms and SNS topics | If checkout breaks, nobody is told |

- **Runbook:** one card per finding with the symptom, how to confirm it, a safe fix with an undo, how to check the fix, and who approves it. The security review found five risks in the first version, which led to sixteen changes.
- **Findings summary:** one page for the head of infrastructure, ordered by risk.

None of the fixes have been run yet. They are the next stage of the project.

## Evidence

Account IDs, IP addresses, resource IDs, and usernames are covered in every screenshot.

**The plan I approved, and the safety check it included**

![The inventory plan](01-plan.png)

![The 18:00 payout check in the plan](02-plan-safety-check.png)

**The agents folder and `CLAUDE.md` in the private working repository**

![The working repository](03-agents-and-claude-md.png)

**Read-only commands on the legacy server through SSM**

![The disk finding](04-ssm-commands.png)

**The double payouts, seen from the merchant's side**

![Two payouts every evening](05-double-payouts.png)

**A runbook card, before the security review**

![Card 1 of the runbook](06-runbook-card.png)

**The security review of the runbook**

![Five risks found by the second agent](07-security-review.png)

**The findings next to the live status page**

![Findings and status page](08-findings-and-status.png)

## How it works

1. The platform runs in my AWS account as one CloudFormation stack.
2. The agents use their own IAM user with limited permissions.
3. I give `infra-engineer` the task, review its plan, and approve it.
4. I read the inventory, runbook, and findings, and they are committed to a private repository.

## What I learned

- An agent can break a rule it was given. One printed a default login into its own session while reading a file, so I treated that login as exposed.
- A second agent that can only read is a useful check. In this project, the security-reviewer agent found risks in the undo steps that could have exposed payout data or reopened both ports.
- A backup file existing doesn't mean it can be restored. All seven old backups passed a gzip test and failed when read as archives.

---

TJ Trueblood · [LinkedIn](https://www.linkedin.com/in/tj-trueblood-3542a6200) · [Medium article](ADD-MEDIUM-ARTICLE-LINK)

Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).
