<div align="center">
  <img src="regent-logo.png" alt="Regent" width="200" />
  <h1>Regent</h1>
  <p><em>Where configuration management meets Rust's type system</em></p>

  [![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
  [![Rust](https://img.shields.io/badge/rust-2024%20Edition-green.svg)](https://www.rust-lang.org/)
  [![Discord](https://img.shields.io/badge/Discord-Join%20our%20server-5865F2?logo=discord&logoColor=white)](https://discord.gg/2gxAW7uzsx)

</div>

## What is Regent?

Regent is a **multi-paradigm configuration management system written in Rust**. It provides an engine for declarative configuration management: you define the expected state of your hosts and Regent assesses or enforces compliance with it.

Built around three concepts — **Expected State**, **Attributes**, and **Compliance** — Regent is designed to be embedded wherever it fits: a single CLI, a distributed system with control nodes and workers, a monitoring agent, or a GitOps loop. Configuration is described in YAML or directly through the Rust API, and is checked and reconciled idempotently.

## Components
### The core engine
| Component | Description |
| --- | --- |
| [**regent-sdk**](https://github.com/regent-project/regent-sdk) | The core engine and library. Define expected state, assess or enforce compliance, connect over SSH/localhost, and distribute tasks over the wire. |
### The practical use cases
| Component | Description |
| --- | --- |
| [**reg**](https://github.com/regent-project/reg) | A lightweight, single-binary CLI for running inventory and expected-state YAML files. Assess or enforce compliance in one command. |
| [**regshell**](https://github.com/regent-project/regshell) | An interactive REPL console for ad-hoc, multiplexed parallel task execution across hosts — similar to `ansible-console`. |
| [**regops**](https://github.com/regent-project/regops) | A GitOps agent that pulls expected-state YAML from a remote Git repo and reconciles localhost on a loop, running as a native systemd service. |

## Example

Describe what you want and let Regent enforce it:

```bash
# Assess compliance of a host against an expected state
reg -i inventory.yaml -s expected_state.yaml -m assess

# Enforce compliance (apply the expected state)
reg -i inventory.yaml -s expected_state.yaml -m enforce
```

The same expected state can be driven interactively from `regshell`, or reconciled automatically on a loop by `regops`.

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

