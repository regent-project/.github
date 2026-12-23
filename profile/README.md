<div align="center">
  <h1>Regent</h1>
  <p><em>Where configuration management meets Rust's type system</em></p>

  [![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
  [![Rust](https://img.shields.io/badge/rust-2024%20Edition-green.svg)](https://www.rust-lang.org/)
  [![Discord](https://img.shields.io/badge/Discord-Join%20our%20server-5865F2?logo=discord&logoColor=white)](https://discord.gg/2gxAW7uzsx)

</div>

## What is Regent?

Regent is a **multi-paradigm configuration management system written in Rust**. It provides an engine for declarative configuration management: you define the desired state of your hosts and Regent assesses or applies it. What cannot be declared, such as restarting a hung application, goes in **runbooks**, kept apart from desired states.

Built around four concepts — **Desired state**, **Attributes**, **Compliance** and **Runbooks** — Regent is designed to be embedded wherever it fits: a single CLI, an interactive console, a GitOps loop on each host, or a fleet-scale control plane managing thousands of hosts live. Configuration is described in YAML or directly through the Rust API, and is checked and reconciled idempotently.

## Components
### The core engine
| Component | Description |
| --- | --- |
| [**regent-sdk**](https://github.com/regent-project/regent-sdk) | The core engine and library. Define desired state, assess compliance or apply it, remediate with runbooks, connect over SSH/localhost, and distribute tasks over the wire. |
### The practical use cases
| Component | Description |
| --- | --- |
| [**reg**](https://github.com/regent-project/reg) | A lightweight, single-binary CLI for running inventory, desired-state and runbook YAML files. Assess, apply or run a runbook in one command. |
| [**regshell**](https://github.com/regent-project/regshell) | An interactive REPL console for ad-hoc, multiplexed parallel task execution across hosts — similar to `ansible-console`. |
| [**regops**](https://github.com/regent-project/regops) | A GitOps agent that pulls desired-state YAML from a remote Git repo and reconciles localhost on a loop, running as a native systemd service. Can report its runs to regency. |
### At fleet scale
| Component | Description |
| --- | --- |
| [**regency**](https://github.com/regent-project/regency) | The fleet-scale control plane: selects hosts by labels, schedules Assess and Apply runs and runbooks (also triggered by monitoring webhooks) over SSH or through regops agents, records every report and shows the whole fleet live in a web UI, or from your terminal with its CLI, `regencyctl`. Horizontally scalable, no single point of failure (RabbitMQ + CouchDB). [Documentation](https://regent-project.github.io/regency/) |

## Example

Describe what you want and let Regent apply it:

```bash
# Assess compliance of a host against a desired state
reg -i inventory.yaml -s desired_state.yaml -m assess

# Apply the desired state (fix what differs)
reg -i inventory.yaml -s desired_state.yaml -m apply
```

### Desired states and runbooks

A desired state holds only what can be checked. When an attribute has no built-in fix, it names a runbook; the attribute's own check then decides whether it worked:

```yaml
# desired_state.yaml
Attributes:
  - Name: myapp answers
    Become: !None
    Detail: !HttpCheck { Url: 'http://localhost:8080/health', Status: [200] }
    Remediate: !Runbook { Name: restart-myapp, Inputs: { service: myapp } }
```

```yaml
# runbooks/restart-myapp.yaml
Name: restart-myapp
From: Host                 # or Runner: the machine running Regent
Inputs:
  service: { Type: String, Required: true }
Actions:
  - Name: keep a trace
    Become: !Sudo
    ContinueOnError: true
    Detail: !Script
      Interpreter: Bash    # Sh, Bash, Python, Pwsh, PowerShell, Cmd
      Inline: journalctl -u "$REGENT_INPUT_SERVICE" -n 200 > /var/tmp/myapp-hang.log
  - Name: restart
    Become: !Sudo
    Detail: !Service { Name: '{{ inputs.service }}', Do: Restart }
```

```bash
reg -i inventory.yaml -s desired_state.yaml -r runbooks/ -m apply
```

### Everywhere else

The same desired state can be driven interactively from `regshell`, or reconciled automatically on a loop by `regops`.

At fleet scale, `regency` assigns desired states to hosts by their labels, selected with Prometheus-style selectors:

```yaml
# assignments/web.yaml
Selector: '{role="web", env=~"prod|staging"}'   # '{}' = every host
Priority: 10                                     # lower runs first
DesiredStates: [nginx, nginx-prod]               # the last one wins
```

Drive it from your laptop, a CI job or a bastion with `regencyctl`, like `kubectl` for a cluster:

```bash
regencyctl login https://regency.example.com
regencyctl get hosts -l env=prod,role=~web   # label filters, as in the web UI
regencyctl run apply --assignment demo/web --wait
regencyctl logs -f <job id>                  # what the job does on its host, live
```

Try it on one machine (RabbitMQ, CouchDB and every regency component, not for production):

```bash
curl -fsSL https://github.com/regent-project/regency/releases/latest/download/install.sh | sh
```

## Contributing

We welcome contributions! The project needs help with:

- **New use cases**: Build generic implementations which can work as is or serve as an inspiration for others
- **New Secret Providers**: Hashicorp Vault, Delinea SecretServer, Azure Key Vault, or any other secure backend
- **New Attributes**: Expand coverage for network management (nftables, firewalld), additional package managers, container orchestration, or cloud resource management
- **Documentation**: Tutorials, real-world examples, and deeper API documentation
- **Testing**: More comprehensive test coverage, especially for edge cases and multi-host scenarios
- **Performance**: Benchmarks, optimizations for large-scale deployments

**Join the conversation** [Regent Discord](https://discord.gg/2gxAW7uzsx)


## License

Regent (each component) is licensed under the [Apache License, Version 2.0](LICENSE).

