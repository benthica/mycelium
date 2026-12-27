<p align="center">
  <img src="assets/brand/banner.jpg" width="100%" alt="Mycelium banner">
</p>

<h1 align="center">Mycelium (<code>v0.1.0</code>)</h1>

<p align="center">
  <strong>Zero-Trust Capability-Market AI Agent Swarm with single-use linear <code>TaskToken</code> handoffs in pure <a href="https://github.com/benthica/isurus">Isurus</a> (<code>v3.5.0</code>).</strong>
</p>

## Pure Isurus Architecture

<p align="center">
  <img src="assets/mycelium_architecture.svg" width="100%" alt="Mycelium — Zero-Trust Capability-Market Swarm">
</p>

| Module | Role &amp; Compiler Guarantee |
| :--- | :--- |
| [`src/token.isr`](src/token.isr) | Pure `uses []` — `linear struct TaskToken` (`E219_USE_AFTER_MOVE`), BLAKE2b-256 handoff chaining, and SMT-provable `clamp_bounty` (`1..=1000`) |
| [`src/swarm.isr`](src/swarm.isr) | Pure `uses []` — `trait AgentNode` + bounded `dispatch_node[A: AgentNode]` (`ReaderAgent`, `PlannerAgent`, `ApproverAgent`), capturing quorum closure, and `uncertain[str]` escalation |
| [`src/mycelium_svg.isr`](src/mycelium_svg.isr) | Pure `uses []` — HTML5 + inline SVG zero-trust swarm map |
| [`src/main.isr`](src/main.isr) | 4-task isolated pipeline writing `./memory/mycelium_map.html` and asserting `rc_live() == 0` |

## Quick Start

```sh
isurus check src/main.isr
isurus test src/token.isr
isurus test src/swarm.isr
isurus run --manifest isurus.toml src/main.isr
isurus prove --emit-smt2 src/token.isr
```
