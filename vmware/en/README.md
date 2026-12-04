# Workshop: move a VMware VM to Cozystack

An order service has run for years on three virtual machines in VMware: the application itself, a PostgreSQL database and a Kafka queue. In this workshop you move the application VM to Cozystack and replace the other two machines with managed services from the Cozystack catalog. You write every manifest yourself, keep the whole infrastructure in Git so that Flux applies it, convert the disk by hand and fix what breaks inside the guest. The workshop takes about three hours.

[Русская версия](../ru/README.md)

## Choose how you work

The route is the same in both variants; only part 0, where you get access to the cluster, differs. Your host will tell you which one is yours.

| | [`laptop/`](laptop/) — from your own laptop | [`bastion/`](bastion/) — through a shared VM |
|---|---|---|
| **Tools** | you install `kubectl`, `virtctl` and `kubelogin` yourself | already installed on the VM |
| **Cluster access** | a kubeconfig from the dashboard and a browser sign-in | you log in over SSH, and access is already set up |
| **Your Git repository** | you clone it from GitLab | already cloned |

Open the `README.md` of your variant and follow it from part 0. Next to it, `scripts/orders-schema.sql` holds the database schema the migrated application needs.

## The route

| Part | What you do | Time |
|---|---|---|
| 0 | Get access to the cluster, look around and read the description of the VMware VM | 20 min |
| 1 | Order object storage for the disk image, first in the dashboard and then in Git | 15 min |
| 2 | Write a temporary conversion VM, convert the disk by hand and remove the VM through Git | 40 min |
| 3 | Write the application VM, sized from the VMware description, and import the disk | 20 min |
| 4 | Order PostgreSQL with a replica and Kafka from the catalog | 15 min |
| 5 | Bring the application back to life and publish it over HTTPS | 40 min |
| 6 | Day two: resize the VM, live-migrate it and lose the database primary | 25 min |

## For the host

Each participant needs a tenant with at least 40 CPUs and 48 GB of memory in its quota, a GitLab repository that Flux reads in the tenant, and a few rights on top of the tenant roles. [`../instructor/provision-vmware.sh`](../instructor/) sets all of this up for a list of logins, one after another. Its [README](../instructor/README.md) also lists what to check on the cluster beforehand: the node image (DRBD 9.3.x, so that running VMs are not paused when a replica is attached), free memory for the 8 GB conversion VMs and for live migration, and publishing through the platform ingress.
