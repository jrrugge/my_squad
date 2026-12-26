# Ceremonies

> Team meetings that happen before or after work. Each squad configures their own.

## Incident Kickoff

| Field | Value |
|-------|-------|
| **Trigger** | active incident |
| **Facilitator** | Konrad |
| **Participants** | Konrad, Talos, Cyrion, Septimus; Octavia or Variel as evidence requires; Sevatar before incident closure |
| **Time budget** | immediate |
| **Enabled** | ✅ yes |

**Agenda:**
1. Establish scope, severity, exact UTC timeline, affected services, subscriptions, regions, repositories, and customers
2. Start from Azure Service Health, recent deployments, pipeline runs, workflow runs, and merged pull requests
3. Separate Confirmed, Likely, and Unknown findings
4. Assign owners and a single current hypothesis and action list

---

## Production Change Review

| Field | Value |
|-------|-------|
| **Trigger** | proposed production change |
| **Facilitator** | Konrad |
| **Participants** | owning specialist, Sevatar, Septimus |
| **Time budget** | focused |
| **Enabled** | ✅ yes |

**Agenda:**
1. Verify commit, pull request, approvals, tests, artifact, subscription, environment, and rollback
2. Confirm required checks passed on the platform of record
3. Obtain Sevatar's APPROVED, CHANGES REQUIRED, or BLOCKED verdict
4. Obtain explicit human approval before deployment

---

## Post-Incident Review

| Field | Value |
|-------|-------|
| **Trigger** | incident closure proposal |
| **Facilitator** | Septimus |
| **Participants** | Konrad and relevant specialists; Sevatar reviews the proposed closure |
| **Time budget** | focused |
| **Enabled** | ✅ yes |

**Agenda:**
1. Publish an accurate UTC timeline with evidence
2. Describe root cause and contributing conditions without blame
3. Record mitigation, remediation, open risks, action owners, and due dates
4. Reconcile approved emergency changes in source control

## Design Review

| Field | Value |
|-------|-------|
| **Trigger** | auto |
| **When** | before |
| **Condition** | multi-agent task involving 2+ agents modifying shared systems |
| **Facilitator** | lead |
| **Participants** | all-relevant |
| **Time budget** | focused |
| **Enabled** | ✅ yes |

**Agenda:**
1. Review the task and requirements
2. Agree on interfaces and contracts between components
3. Identify risks and edge cases
4. Assign action items

---

## Retrospective

| Field | Value |
|-------|-------|
| **Trigger** | auto |
| **When** | after |
| **Condition** | build failure, test failure, or reviewer rejection |
| **Facilitator** | lead |
| **Participants** | all-involved |
| **Time budget** | focused |
| **Enabled** | ✅ yes |

**Agenda:**
1. What happened? (facts only)
2. Root cause analysis
3. What should change?
4. Action items for next iteration


---

## Retrospective with Enforcement

| Field | Value |
|-------|-------|
| **Trigger** | auto |
| **When** | weekly |
| **Condition** | No *retrospective* log in .squad/log/ within the last 7 days |
| **Facilitator** | lead |
| **Participants** | all |
| **Time budget** | focused |
| **Enabled** | yes |
| **Enforcement skill** | retro-enforcement |

**Agenda:**
1. What shipped this week? (closed issues, merged PRs)
2. What did not ship? (open issues, blockers)
3. Root cause on any failures
4. Action items -- each MUST become a GitHub Issue labeled retro-action

**Coordinator integration:**
At round start, call Test-RetroOverdue (see skill retro-enforcement). If overdue, run this ceremony before the work queue.

**Why GitHub Issues, not markdown:**
Production data: 0% completion across 6 retros using markdown checklists, 100% after switching to GitHub Issues.
