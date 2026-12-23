<p align="center">
  <img src="assets/mycelium_architecture.svg" width="100%" alt="Mycelium — Zero-Trust Capability-Market Swarm">
</p>

<h1 align="center">Mycelium (<code>v0.1.0</code>)</h1>

<p align="center">
  <strong>Zero-Trust Capability-Market AI Agent Swarm with single-use linear <code>TaskToken</code> handoffs in pure <a href="https://github.com/yantna/yant">Yant</a> (<code>v2.9</code>).</strong>
</p>

## Pure Yant Architecture

| Module | Role &amp; Compiler Guarantee |
| :--- | :--- |
| [`src/token.yant`](src/token.yant) | Pure `uses []` — `linear struct TaskToken` (`E219_USE_AFTER_MOVE`), BLAKE2b-256 handoff chaining, and SMT-provable `clamp_bounty` (`1..=1000`) |
| [`src/swarm.yant`](src/swarm.yant) | Pure `uses []` — `trait AgentNode` + bounded `dispatch_node[A: AgentNode]` (`ReaderAgent`, `PlannerAgent`, `ApproverAgent`), capturing quorum closure, and `uncertain[str]` escalation |
| [`src/mycelium_svg.yant`](src/mycelium_svg.yant) | Pure `uses []` — HTML5 + inline SVG zero-trust swarm map |
| [`src/main.yant`](src/main.yant) | 4-task isolated pipeline writing `./memory/mycelium_map.html` and asserting `rc_live() == 0` |

## Quick Start

```sh
yant check src/main.yant
yant test src/token.yant
yant test src/swarm.yant
yant run --manifest yant.toml src/main.yant
yant prove --emit-smt2 src/token.yant
```
