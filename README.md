# NovaPay — AI-Agent-Driven Infrastructure Assessment on AWS

**Role:** Infrastructure & Operations Engineer · **Stack:** AWS · Claude Code · AI agents · AWS Systems Manager · CloudWatch · Linux · Git/GitHub

![Solution architecture](architecture.png)

## The problem
A payments platform deployed in my own AWS account, in an engagement based on a real fintech scenario: a serverless app (API Gateway, Lambda, DynamoDB, S3) plus one legacy EC2 server that pays the merchants every evening. No documentation, no inventory, and the previous admin was gone. The ask from the engineering lead: "Tell me what we have."

## What I did
- Directed a team of AI agents (Claude Code), each defined as a file in `.claude/agents/`, and wrote the agents' memory (`CLAUDE.md`) with the rules: read only, never print a secret, plan first and wait for my OK.
- Had the `infra-engineer` agent assess the legacy server through AWS Systems Manager (SSM Run Command: no passwords, no SSH keys) and the serverless side in CloudWatch (Lambda metrics, logs, alarms).
- Reviewed every plan before approving it, and checked every finding myself.
- Had a second, independent `security-reviewer` agent review the runbook.

## Results
- **6 operational risks found**, each matched to a row of the platform's status page:

| # | Risk | Evidence | Impact |
|---|---|---|---|
| 1 | Disk 93% full (a 5.5 GB debug log that never stops) | `df -h` through SSM: 608 MB free | When it fills, the payouts stop |
| 2 | Payouts job scheduled twice | Two timers in `/etc/cron.d` at 18:00 | Merchants paid twice: $1,654.27 in the last 7 days, $5,027.38 since October 12 |
| 3 | SSH open to the internet with root login, and an old admin page on port 8081 with a default password | Security group + `sshd` settings | Anyone could try to get in, or change where payouts go |
| 4 | Backups stopped 42 days ago, and none ever left the server | Backup folder + empty backups bucket | No way to recover the data |
| 5 | The API has no alarm | CloudWatch alarms | If checkout breaks, nobody is told |
| 6 | Public receipts bucket | Security review of the status page | Payment receipts exposed |

- **Incident runbook:** `RUNBOOK.md`, one card per risk (symptom, how to confirm, safe fix, how to verify, who to call), validated by a second, independent security-review agent.
- **Prioritized remediation plan:** `FINDINGS.md`, one page for the engineering lead, ordered by risk, in business terms (money, customers, data).

## Evidence
| What it shows | Screenshot |
|---|---|
| The agent's plan and my approval | ![plan](01-plan-and-go.png) |
| The agents and CLAUDE.md in the repo | ![agents](02-agents-and-claude-md.png) |
| The read-only commands on the legacy server through SSM | ![ssm](03-ssm-commands.png) |
| Two identical payouts each evening | ![payouts](04-double-payouts.png) |
| A runbook card | ![runbook](05-runbook-card.png) |
| The findings | ![findings](06-findings.png) |
| The status page | ![status](07-status.png) |
| Findings matched to status rows | ![status match](08-status-match.png) |

## How it works
1. The platform runs in my AWS account (one CloudFormation stack).
2. The agent gets its own limited AWS identity, read only.
3. I give the `infra-engineer` agent the assessment, review its plan, then approve it.
4. I review the inventory, the runbook and the findings, and commit them.

## What I learned
- Directing agents is an engineering skill of its own: clear role files, hard rules (read only, plan first), and a second agent reviewing the first one's work caught what a single pass would have missed.
- An agent's plan is a proposal, not a fact. Checking findings myself — including catching a region mismatch in the agent definitions before any command ran — is where the judgment lives.
- Legacy servers fail quietly: a debug log, a duplicated cron job, and backups that stopped weeks ago. A runbook written before the incident is worth more than heroics during one.

—

Robert Hazekamp · [LinkedIn](https://www.linkedin.com/in/robhazekamp/) · [Medium](https://medium.com/@roberthazekamp/backups-stopped-42-days-ago-and-nobody-knew-an-ai-agent-driven-infrastructure-assessment-on-aws-00aed47c048f)
Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).
