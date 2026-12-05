# Contributing to mirops

Thanks for your interest in mirops — the open-source Kubernetes operator that keeps a live mirror of your cluster: its dependency graph, the blast radius of what's broken, and the risk per namespace. Contributions of all kinds are welcome: bug reports, features, and docs.

By participating you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md).

## The ecosystem

Mirops keeps a live mirror of your Kubernetes cluster — every workload, Service, volume and add-on, what
depends on what, and what is broken right now — so you know what a failure or a change would break
before it happens. It's a few repositories that work together:

| Repo | What it is |
| --- | --- |
| **mirops** (this repo) | The operator. Keeps the live **ClusterMirror** — the cluster's dependency graph and what's at risk right now — and publishes it as a report; runs upgrade analysis when it's turned on. |
| **mirops-cli** | `mirops scan` — checks a change, a namespace's state or a Kubernetes upgrade against those reports, in CI. |
| **mirops-action** | The GitHub Action that installs the CLI and runs `mirops scan` in a workflow. |
| **mirops-headlamp-plugin** | The Headlamp plugin that shows the mirror and the upgrade analyses. |
| **helm-charts** | The Helm chart that installs the operator. |
| **mirops-compat** | The community add-on ↔ Kubernetes compatibility matrix that upgrade analysis checks add-ons against. |

Add-on compatibility data belongs in **mirops-compat**, and what a deploy check blocks in **mirops-cli** — not here.

## Getting started

Prerequisites: Go (see `go.mod`), `make`, Docker, and a cluster (minikube, kind, EKS, AKS) to run against.

```bash
make generate    # deepcopy code
make manifests   # CRDs and RBAC from the types
make lint        # golangci-lint
make test        # unit tests
make build       # the manager binary
make run         # run the operator from your host against the current kubectl context
make run UPGRADE=true   # … with upgrade analysis on
```

> **`internal/compat/matrix.yaml`**: the operator embeds the compatibility matrix at build time via
> `go:embed`. The file is **not** committed — CI fetches it from the `mirops-compat` OCI artifact. To
> build locally, copy a matrix in first: `cp ../mirops-compat/dist/matrix.yaml internal/compat/matrix.yaml`
> (it is git-ignored).

## Making a change

1. **Fork** and branch from **`main`** (`feat/…`, `fix/…`, `docs/…`).
2. Keep the change focused. Add or adjust tests for behavior changes.
3. Run `make lint test build` before pushing — CI runs the same.
4. Open a PR **against `main`** with a Conventional Commits title.

### Commit & PR conventions

PR titles follow **[Conventional Commits](https://www.conventionalcommits.org/)**. Pull requests are
squash-merged, so the title becomes the commit on `main`:

```
feat: …      # a new feature
fix: …       # a bug fix
docs: …      # documentation only
ci: …        # CI and release workflows
refactor: …  # no behavior change
test: …      # tests only
chore: …     # tooling, dependencies
```

`feat` cuts a minor release, `fix` (and `perf`) a patch; `docs`, `ci`, `refactor`, `test` and `chore`
cut none. A breaking change adds a `!` (`feat!: …`) or a `BREAKING CHANGE:` footer.

## How releases work

Every change goes **branch → `main`**, squash-merged. On each merge, semantic-release reads the commit,
publishes the next `vX.Y.Z` GitHub Release and pushes the operator images to
`ghcr.io/miropshq/mirops` (amd64 and arm64).

The Helm chart is released separately, from **helm-charts**: a new operator version reaches
`helm install` when the chart is bumped to it.

## Reporting bugs & requesting features

Open an issue with what you expected, what happened, the operator version, the Kubernetes version and provider, and the relevant part of the report or `kubectl describe clustermirror` (redacted). For security issues, **do not** open a public issue — see [SECURITY.md](SECURITY.md).

## License

By contributing, you agree that your contributions are licensed under the project's
[Apache License 2.0](LICENSE).
