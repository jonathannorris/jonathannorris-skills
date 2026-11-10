---
name: dt-help-channels
description: Pick the right Dynatrace internal Slack help channel for a PR review request or help question about delivery, infra, platform, or Heimdall access topics, and draft a short ready-to-paste message in the user's voice. Use when the user asks "where do I post this", "which channel for X", "who owns Y", needs a reviewer channel for a state-repo/GitOps/Terraform/repo-settings PR, or mentions the archived #help-analytics-platform-delivery channel. Triggers: "help channel", "where to post", "which slack channel", "who do I ask", "post this PR", "get a review", "promotion stuck", "argocd", "state-repo-check", "harbor", "quality gate", "vault access", "dns", "waf", "allowlist", "terraform", "node pool", "service onboarding", "heimdall", "heimdall PR", "access request", "grant access", "sso permission", "oauth client", "iam policy", "client secret rotation", "draft a message", "draft a help post".
---

# Dynatrace Help Channels (Delivery / Platform)

`#help-analytics-platform-delivery` was archived on 2026-11-06 (read-only, history still
searchable). Never suggest it. Use the mapping below.

## Channel Map

| Channel | Link | Topics |
|---------|------|--------|
| `#help-service-delivery` | <https://dynatrace.enterprise.slack.com/archives/C0BP5A7FEEN> | Promotion / phased release; Delivery Management 2.0; GitOps state repos (`dtp-dev`, `dtp-hard`, `dtp-state-prod`, etc.) and state-repo-check failures; ArgoCD / Argo Workflows / GitOps tooling; onboarding new services (base chart, landingzone); Juno Service Onboarding template |
| `#news-service-delivery` | <https://dynatrace.enterprise.slack.com/archives/C0BPZLDF35E> | Announcements only (read, don't post questions) |
| `#help-delivery-tooling-and-enablement` | <https://dynatrace.enterprise.slack.com/archives/C0CB0TR2JSV> | GitHub, Harbor, image and chart publishing issues; repo administration; new repo and repo settings PRs |
| `#help-dtp-qualitygates` | <https://dynatrace.enterprise.slack.com/archives/C04JKB1QDPX> | Quality Gates issues and questions |
| `#help-triforce` | <https://dynatrace.enterprise.slack.com/archives/C0ARN1GGTRP> | 3rd Gen SaaS cloud infra and PRs (AWS/Azure/GCP Terraform); 3rd Gen Kubernetes scheduling and resources (nodes, CPU/memory, PDBs, taints) |
| `#help-platform-infrastructure-services` | <https://dynatrace.enterprise.slack.com/archives/C06HW4GB5EF> | Vault / secrets management and access; Postgres, RabbitMQ, Kafka, Redis; monitoring, self-monitoring, logging gaps |
| `#help-traffic-engineering` | <https://dynatrace.enterprise.slack.com/archives/C0A4ZET3ERM> | Networking, DNS, latency, cloud network connections, WAF, IP allowlisting |
| `#help-ico` | <https://dynatrace.enterprise.slack.com/archives/C0AT3UKF4QZ> | 2nd Gen SaaS cloud infra issues and PRs |

Access/identity topics (repo: `~/git/heimdall-dt-saas-managed`; see `dtp-environments` skill for structure):

| Channel | Topics |
|---------|--------|
| `#help-oauth` | OAuth clients (`oauth-clients/`), SSO client config, client secret rotation via IDM UI |
| `#help-iam` | IAM policy semantics, policy statements, level scoping (`policy-definitions/`) |
| `#help-heimdall-dt` | Heimdall PRs and everything else: service/group definitions, group membership, Jenkins CI failures, Entra access packages |

## Decision Rules

1. Classify by what is broken or being changed, not by which repo the PR is in. A state-repo
   PR is not automatically `#help-service-delivery`; for any PR, check the changed paths and
   the auto-requested reviewers first:

   ```bash
   gh pr view <n> -R <owner/repo> --json files,reviewRequests \
     -q '{files: [.files[].path], reviewers: [.reviewRequests[] | (.login // .name // .slug)]}'
   ```

   State-repo path routing (`dtp-dev`, `dtp-hard`, `dtp-state-prod`):

   | Path touched | Channel |
   |--------------|---------|
   | `<install>/infra/<cloud>/<cap>/infra-vault/`, `vault_config.tf` | `#help-platform-infrastructure-services` |
   | `<install>/infra/<cloud>/...` (other Terraform, node pools) | `#help-triforce` |
   | `<ring>/<cap>/app/...`, `landingzone/`, `_argocd/`, `workflow/` | `#help-service-delivery` |

   If a PR mixes paths, go with the team owning the substantive change (e.g. vault `.tf` plus
   the `global.yaml` toggle that enables it: PIS).
2. Common disambiguations:
   - Promotion PR stuck, ring not progressing, ArgoCD out of sync: `#help-service-delivery`
   - State repo PR fails `state-repo-check`: `#help-service-delivery`
   - State repo PR enabling a Vault plugin/mount/policy (`infra-vault/`): `#help-platform-infrastructure-services`, not service delivery
   - Image won't pull, chart not published, Harbor permissions: `#help-delivery-tooling-and-enablement`
   - Pod pending / evicted / OOM due to node capacity, PDB blocks rollout: `#help-triforce`
   - App-level OOM or resource tuning in your own values file: your own team first; `#help-triforce` only if node/cluster-level
   - Vault path missing, ExternalSecret can't read secret: `#help-platform-infrastructure-services`
   - Missing self-monitoring data / logs not ingested: `#help-platform-infrastructure-services`
   - Ingress, DNS record, 403 from WAF, egress to external host: `#help-traffic-engineering`
   - Quality gate failing a promotion: `#help-dtp-qualitygates`
   - Terraform PR: 3rd Gen (DTP / `dtp-*` clusters) -> `#help-triforce`; 2nd Gen (classic SaaS) -> `#help-ico`
   - Heimdall PR review (any change to `heimdall-dt-saas-managed`): `#help-heimdall-dt`; OWNERS auto-assigns reviewers, so only post if it's stalled
   - Heimdall PR adding/changing an OAuth client: `#help-oauth`
   - "Why does this policy not grant X" / 403 despite binding: `#help-iam`
   - Can't log in to a DT tenant / missing employee access: `#help-heimdall-dt`
   - Workload (not employee) needs a secret or token from Vault: `#help-platform-infrastructure-services`, not Heimdall
3. If nothing clearly fits, pick the best fit; owners will redirect.

## Output

Always do all three, with no preamble:

1. **Channel**: the channel name, its full link as a bare URL (not a markdown link), and a one-line reason;
   e.g. `#help-service-delivery <https://dynatrace.enterprise.slack.com/archives/C0BP5A7FEEN>; state-repo-check failure`.
   Omit the link if the table has none.
2. **Draft**: a ready-to-paste message in the user's voice, as plain text on its own lines.
   No `>` blockquotes, no code fences, no bullets or quote characters around it.
3. **Clipboard**: copy the draft to the clipboard and say "Copied to clipboard." (note any `<placeholders>` left to fill).

```bash
printf '%s' '<draft>' | pbcopy
```

Escape single quotes in the draft (`'\''`). On macOS use `pbcopy`. If it is missing (Linux), try
`xclip -selection clipboard`, then `xsel --clipboard --input`, then `wl-copy`; if all fail, just
say so. Re-copy whenever the draft is revised.

Never post on the user's behalf; clipboard is as far as it goes.

## Drafting Rules

- Always open with a friendly Slack emote code plus a one-word greeting, e.g. `:wave: Hi!`,
  `:wave: Hey!`, `:smile: Howdy!`; vary it. Use the `:code:` form, not a unicode emoji.
- After the greeting, 1-2 sentences max. Plain English, casual, no filler.
- No longer greetings like "Hi team, hope you're well".
- No thanks-in-advance, no apologies, no "quick question".
- Lead with the ask or the problem; put the link (PR, error, run) inline.
- Include only the detail someone needs to act: what's broken, where (cluster/ring/repo), link.
- Contractions and abbreviations (IIUC, FYI) are fine where natural.
- No em dashes, no superlatives, no emoji beyond the opening one.
- If key info is missing (PR link, cluster, error), use a `<placeholder>` rather than asking.

### Examples

PR review:
:wave: Hi! Could someone take a look at this landingzone PR for feature-management-service? <link>

Stuck promotion:
:wave: Hey! Promotion of feature-management-service to prod-early-adopter has been stuck for ~2h; ArgoCD shows OutOfSync on dtp-prod1. <link>

State-repo-check failure:
:smile: Hi! state-repo-check is failing on this PR with `<error>` and I'm not sure why; the values file looks fine to me. <link>

Heimdall:
:wave: Hi! Need a review on this Heimdall PR adding `<permission>` to `<group>` for development. <link>

Vault:
:wave: Hey! Our ExternalSecret on dtp-dev1 can't read `<vault-path>` (403); did something change with the policy? <link>
