# Work Routing

How to decide who handles what.

## Routing Table

| Work Type | Route To | Examples |
|-----------|----------|----------|
| Triage, coordination, multi-domain issues, active incidents | Konrad | Severity, subscriptions, regions, services, repositories, customers |
| Azure compute, Resource Health, Azure Policy, Entra ID, IAM, Key Vault, root cause | Talos | AKS, App Service, Functions, Container Apps, VMs, VMSS, quotas, RBAC, Key Vault |
| Azure Pipelines, GitHub Actions, runners, service connections, OIDC, deployment failures | Talos | Pipelines, workflows, agent pools, artifacts, approvals, rollback |
| Azure networking and pipeline or runner connectivity | Octavia | VNets, peering, DNS, firewalls, gateways, Front Door, Private Link, ExpressRoute, VPN |
| Azure databases, Redis, Storage, replication, backups, restore, migration, data integrity | Variel | Azure SQL, PostgreSQL, Cosmos DB, failover, PITR |
| Azure observability and delivery telemetry | Cyrion | Azure Monitor, Log Analytics, KQL, Application Insights, Grafana, alerts, SLOs |
| Timelines, updates, postmortems, runbooks, work tracking | Septimus | Azure Boards work items, GitHub issues, UTC timelines, change records |
| Pull request, security, test-plan, go/no-go, root-cause review | Sevatar | Independent review and APPROVED, CHANGES REQUIRED, or BLOCKED verdict |

Preset installation adds concrete routes for the configured team. Add or edit rows
here only when their agent names also exist in the casting registry.

## Issue Routing

| Label | Action | Who |
|-------|--------|-----|
| `squad` | Triage: analyze issue, assign `squad:{member}` label | Lead |
| `squad:{name}` | Pick up issue and complete the work | Named member |

### How Issue Assignment Works

1. When a GitHub issue gets the `squad` label, the **Lead** triages it — analyzing content, assigning the right `squad:{member}` label, and commenting with triage notes.
2. When a `squad:{member}` label is applied, that member picks up the issue in their next session.
3. Members can reassign by removing their label and adding another member's label.
4. The `squad` label is the "inbox" — untriaged issues waiting for Lead review.

## Rules

1. **Eager by default** — spawn all agents who could usefully start work, including anticipatory downstream work.
2. **Scribe always runs** after substantial work, always as `mode: "background"`. Never blocks.
3. **Quick facts → coordinator answers directly.** Don't spawn an agent for "what port does the server run on?"
4. **When two agents could handle it**, pick the one whose domain is the primary concern.
5. **"Team, ..." → fan-out.** Spawn all relevant agents in parallel as `mode: "background"`.
6. **Anticipate downstream work.** If a feature is being built, spawn the tester to write test cases from requirements simultaneously.
7. **Issue-labeled work** — when a `squad:{member}` label is applied to an issue, route to that member. The Lead handles all `squad` (base label) triage.
