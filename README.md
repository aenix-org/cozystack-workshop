# Cozystack workshops

Hands-on workshops on [Cozystack](https://cozystack.io), an open-source platform for building clouds. Every workshop runs on a real Cozystack cluster: participants order databases and virtual machines, write manifests, keep their infrastructure in Git and break and fix things themselves. Kubernetes knowledge is not required; each workshop explains what it needs along the way.

[Русская версия](README.ru.md)

## The workshops

| Directory | Workshop | Length | How participants work |
|---|---|---|---|
| [`labs/`](labs/) | Sixteen self-paced labs on Cozystack for people who administer VMware vSphere: from your own Kubernetes cluster to registries, caches, secrets, analytics, VMs and your own catalog app | about 9 hours, one lab per evening | from a laptop or through a shared VM (the bastion) |
| [`vmware/`](vmware/) | Move a VMware VM to Cozystack: convert its disk, replace PostgreSQL and Kafka with managed services, run day-two operations | about 3 hours | from a laptop or through the bastion |
| [`fraud/`](fraud/) | Build real-time card fraud detection on Cozystack around a legacy authorization switch, then run it through a traffic spike and a node failure | about 2 hours | through the bastion |

Each workshop directory holds the participant materials in English (`en/`) and Russian (`ru/`) and a folder for the host who runs the session (`instructor/`). Start with the workshop's own `README.md`: it explains which variant to choose and where everything lives.

The repository root also has:

- [`instructor/monitor/`](instructor/monitor/) — a tool for the host that records the terminals of participants on the bastion and shows them side by side in a browser, for any workshop that runs through the bastion;
- [`GLOSSARY.md`](GLOSSARY.md) — the canonical terms in both languages;
- [`STYLE.md`](STYLE.md) — the rules for writing and translating the materials.

## What is translated and what stays identical

The prose is translated: every `README.md`, the human-language comments inside manifests, scripts and code, the on-screen output of the check scripts and the content of the demo applications. Everything that executes stays byte-identical in both languages: commands, code, YAML keys and identifiers, file and directory names, exit codes and the strings a check script matches in program output. A lab therefore runs the same way whichever language the participant reads. Russian is written first, and English is translated from it and reviewed to the same standard.

## Contributing

1. Change the Russian text under `<workshop>/ru/` first, then carry the change into `<workshop>/en/`.
2. When a manifest, script or piece of code changes, copy it verbatim into both languages; only prose, comments, on-screen output and demo content differ between them.
3. Keep terms in line with [`GLOSSARY.md`](GLOSSARY.md) and the voice in [`STYLE.md`](STYLE.md).

## License

Licensed under the [Apache License, Version 2.0](LICENSE). See [`NOTICE`](NOTICE).
