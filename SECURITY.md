# Security Policy

mirops is a Kubernetes operator that runs in your cluster: it reads the cluster's state to keep a live mirror — the dependency graph and what's at risk right now — and publishes it as a report. When upgrade analysis is turned on, it also checks the cluster against a target Kubernetes version. We take its security seriously and appreciate responsible disclosure.

## Supported versions

Security fixes land on the latest release. We recommend always running the most recent one.

| Version | Supported |
| --- | --- |
| latest release | ✅ |
| older releases | ❌ (please upgrade) |

## Reporting a vulnerability

**Please do not open a public issue for security vulnerabilities.**

Report privately through either channel:

- **GitHub private vulnerability reporting** — *Security → Report a vulnerability* on the repository.
  This opens a private advisory visible only to the maintainers.
- **Email** — [security@mirops.com](mailto:security@mirops.com).

Please include a description of the issue and its impact, steps to reproduce, and the affected version(s) and environment (Kubernetes version and provider). A minimal manifest or a redacted `.mirops` report helps.

### What to expect

- **Acknowledgement** within a few business days.
- An assessment and, if confirmed, a fix timeline shared with you.
- Credit in the advisory once a fix is released, unless you prefer to remain anonymous.

## Scope & hardening notes

- **Two deployments, two roles.** The **controller manager** reads cluster state cluster-wide and writes
  only Mirops' own resources (ClusterMirror, UpgradeAnalysis, RemediationPlan and their status), its
  CRDs (installed at startup), leases and events. The **remediation manager** is the only component
  that changes workloads — deleting pods, scaling Deployments, cordoning nodes — and only to run a
  RemediationPlan a person approved (`spec.approved: true`). Review the chart's RBAC before widening it.
- **Reports are sensitive.** A report (`<name>.mirops`) lists workloads, namespaces, volumes, nodes and
  versions — never Secret data (ConfigMaps and Secrets by name only). Restrict who can read the
  destination you configure (a file, S3, Azure Blob or a PVC).
- **The report service.** The operator serves reports over plain HTTP inside the cluster
  (`mirops-reports`, port 8084) with no authentication — anything that can reach the Service can read
  them. Restrict it with a NetworkPolicy if that matters in your cluster.
- **Cloud credentials.** For S3 or Azure Blob, prefer cloud identity (IRSA or EKS Pod Identity, Azure
  Workload Identity) over long-lived keys, scoped to write the report only.
- **AI is optional and off by default.** When an UpgradeAnalysis turns it on, the analysis's findings —
  workload names, issues and versions — are sent to the provider you configure (Anthropic or OpenAI),
  with the API key from the Secret you reference.

Thank you for helping keep Mirops and its users safe.
