# Architecture

SAGE is built to let game developers focus on gameplay, not Rust or Substrate internals. Below is the high-level design showing how your game code plugs into the on-chain framework:

![Sage Architecture WIP](https://raw.githubusercontent.com/ajuna-network/sage-playground/refs/heads/tutorial/tutorial/docs/sage-architecture-wip.svg)

## Core Runtime Pallet (`pallet-sage`)

- **Asset-State Engine**  
  Implements a declarative DSL for defining asset schemas (fields, types, indices) and transition specs (pre-/post-conditions, input/output definitions).  
- **Rule Engine**  
  On-chain evaluation of compact DSL rules ensures deterministic, auditable enforcement of game logic.  
- **Composable I/O Graph**  
  Transitions consume one or more input assets and emit outputs, enabling Lego-style composition of complex mechanics.  
- **Hot-Swappable Specs**  
  Minor rule tweaks can be signaled & upgraded via governance proposals—no need for a full runtime fork.  
- **Substrate-Native**  
  Inherits fork-less upgrades, automatic weight accounting, multi-sig governance, and structured event emission out of the box.

## SageGameTransition Trait & `GameImplementation`

- **`SageGameTransition` Trait**  
  The only trait your game runtime must implement. It exposes callbacks for each transition defined in your DSL.  
- **Associated `SageApi`**  
  A concise, runtime-defined struct that bundles together all the pallets and types your game needs (balances, assets, governance, randomness, etc.).  
- **`GameImplementation`**  
  Your game logic lives here. By implementing `SageGameTransition` against the provided `SageApi`, you get:
  - Typed access to on-chain storage & balances  
  - Helper methods to mint/burn/update assets  
  - Automatic event emission and indexing hooks  

## Client & Tooling Layers

### Unity / C# SDK

- **Codegen**  
  Generates C# classes for your asset schemas and transitions so you can work with strongly-typed objects in Unity.  
- **`SageBehaviour` Components**  
  MonoBehaviours to hook UI elements and scene logic into on-chain calls.  
- **RPC Connector**  
  Configurable endpoint for Polkadot-JS or any Substrate node—dispatch your transitions directly from C#.

### TypeScript / Web SDK

- **JSON Schema**  
  Mirror of your on-chain DSL that can be consumed by dApps, dashboards, or analytics pipelines.  
- **Client Library**  
  Helpers to submit extrinsics, subscribe to events, and parse asset-state updates in Node.js or browser contexts.

### CLI & Codegen Tools

- **`sage-cli`**  
  Scaffold new game projects, generate type bindings (Rust, C#, TS), and validate your DSL specs before deployment.

## Off-Chain Indexer & Analytics

- **Event Extraction**  
  Every transition emits structured events; an off-chain indexer ingests these into a queryable database (Postgres, ElasticSearch).  
- **Replay & Simulation**  
  Use the indexed data to run headless simulations, build dashboards, or feed Machine Learning pipelines.  
- **Researcher APIs**  
  Prebuilt scripts (TypeScript, Python) demonstrate querying SAGE data, benchmarking performance, and auditing rule-sets.

## Governance & Upgrades

- **DAO-Driven Spec Changes**  
  Propose rule tweaks or new transition definitions as on-chain governance motions.  
- **Fork-less Upgrades**  
  Leverage Substrate’s runtime upgrade system to push spec changes without downtime.  
- **Treasury & Grant Integration**  
  Backed by Polkadot Treasury Proposal #5322, Web3 Foundation Grant W3F-2023-007, and Ajuna Community Grants—ensuring sustainable development and community-driven evolution.

---

With this architecture, game teams can write **one** `GameImplementation` in Rust, **one** set of type-safe client bindings, and immediately deploy **cross-game-compatible**, **governable**, and **analytics-ready** on-chain gameplay.
