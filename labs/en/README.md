# Cozystack hands-on labs

Sixteen labs for people who administer VMware vSphere and want to understand Cozystack by working with it, not from slides. You do not need to know Kubernetes: each lab explains the new ideas through what you already know from vSphere and says where the analogy stops working.

The labs are self-paced. Each takes 15 to 50 minutes, and the whole set takes about nine hours, so it is best taken one lab per evening rather than in one sitting. Every lab ends with a `check.sh` script that confirms the result works, not just that a file was applied.

[Русская версия](../ru/README.md)

## Choose how you work

The same labs come in two variants, and they differ only in where you work with the cluster from. Your host will tell you which one is yours.

| | [`laptop/`](laptop/labs/) — from your own laptop | [`bastion/`](bastion/labs/) — through a shared VM |
|---|---|---|
| **Tools** | you install `kubectl`, `virtctl` and `kubelogin` yourself | already installed on the VM |
| **Cluster access** | a kubeconfig from the dashboard and a browser sign-in | you log in over SSH, and access is already set up |
| **Materials** | you clone this repository | already in `~/workshop` on the VM |

On the bastion, `~/workshop` is a copy of `labs/en/bastion/`, so the paths in the labs, such as `~/workshop/labs/01-deploy`, start there.

## The labs

| Lab | About | Time | From a laptop | Through the bastion |
|---|---|---|---|---|
| 0 · Your own cluster | get yourself a Kubernetes cluster in ten minutes | 15 min | [`laptop`](laptop/labs/00-cluster/) | [`bastion`](bastion/labs/00-cluster/) |
| 1 · First application | deploy an application with one file and one command | 25 min | [`laptop`](laptop/labs/01-deploy/) | [`bastion`](bastion/labs/01-deploy/) |
| 2 · Self-healing | delete a replica and see what happens | 25 min | [`laptop`](laptop/labs/02-selfheal/) | [`bastion`](bastion/labs/02-selfheal/) |
| 3 · Scaling | apply load and watch the replicas grow | 30 min | [`laptop`](laptop/labs/03-scale/) | [`bastion`](bastion/labs/03-scale/) |
| 4 · Rollout and rollback | change the version under load, with no downtime | 30 min | [`laptop`](laptop/labs/04-rollout/) | [`bastion`](bastion/labs/04-rollout/) |
| 5 · Infrastructure in Git | describe everything in a repository and ship it with a push | 40 min | [`laptop`](laptop/labs/05-gitops/) | [`bastion`](bastion/labs/05-gitops/) |
| 6 · Your own registry | Harbor, building a Go service, deploying from your own registry | 45 min | [`laptop`](laptop/labs/06-harbor/) | [`bastion`](bastion/labs/06-harbor/) |
| 7 · Cache | Redis in front of a slow backend, the gain in numbers | 50 min | [`laptop`](laptop/labs/07-redis/) | [`bastion`](bastion/labs/07-redis/) |
| 8 · Secrets | move a password out of the manifest into OpenBao | 50 min | [`laptop`](laptop/labs/08-openbao/) | [`bastion`](bastion/labs/08-openbao/) |
| 9 · Analytics | a million rows and a report in milliseconds | 45 min | [`laptop`](laptop/labs/09-clickhouse/) | [`bastion`](bastion/labs/09-clickhouse/) |
| 10 · Documents | MongoDB where records have different shapes | 45 min | [`laptop`](laptop/labs/10-mongodb/) | [`bastion`](bastion/labs/10-mongodb/) |
| 11 · Mobile build | build an APK in the cluster and drop it into a bucket | 40 min | [`laptop`](laptop/labs/11-android/) | [`bastion`](bastion/labs/11-android/) |
| 12 · A VM alongside | legacy doesn't need to be containerized to move over | 30 min | [`laptop`](laptop/labs/12-vm/) | [`bastion`](bastion/labs/12-vm/) |
| 13 · Your own app in the catalog | package an application as a Cozystack app | 40 min | [`laptop`](laptop/labs/13-catalog/) | [`bastion`](bastion/labs/13-catalog/) |
| 14 · Observability | find the traces of your own load in the graphs | 30 min | [`laptop`](laptop/labs/14-observability/) | [`bastion`](bastion/labs/14-observability/) |
| 15 · What to do on Monday | which system to start with and what to promise management | 20 min | [`laptop`](laptop/labs/15-monday/) | [`bastion`](bastion/labs/15-monday/) |

Start with lab 0: it creates the cluster that the later labs use, and it asks you not to delete it.

## What else is here

- `laptop/check/` and `bastion/check/` — the shared library that every `check.sh` uses; its README explains how to read a check report.
- [`demo/`](demo/) — a small demo application and a load generator that the host can run during the session.
- [`REQUIREMENTS.md`](REQUIREMENTS.md) — what a venue needs to run the labs: tenant quotas, the order in which tenants are created and the platform version. Participants do not need it.
- [`CONVENTIONS.md`](CONVENTIONS.md) — how the labs are written, for authors.
- [`../instructor/12-vm/`](../instructor/12-vm/) — host tooling that prepares lab 12 in every tenant at once.

The labs were written and verified on Cozystack v1.6.1.
