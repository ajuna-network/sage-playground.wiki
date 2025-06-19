# API Reference

The SAGE API Reference covers all on-chain and off-chain interfaces for building, deploying, and interacting with SAGE games.

---

## 1. Substrate Pallet API (`pallet-sage`)

### 1.1 Extrinsics

| Call                                                                    | Description                                             | Parameters                                                                      |
| ----------------------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `create_schema(origin, schema: Vec<u8>)`                                | Register or upgrade an asset schema spec (encoded DSL). | `schema`: Serialized `asset_schema!` JSON or binary.                            |
| `execute_transition(origin, transition: Vec<u8>, inputs: Vec<AssetId>)` | Execute a transition defined in the spec.               | `transition`: Serialized transition name or ID; `inputs`: Asset IDs to consume. |

**Usage in Runtime:**

```rust
// Dispatching a craft transition in another pallet
T::Sage::execute_transition(
    Origin::signed(caller),
    b"craft".to_vec(),
    vec![mat1_id, mat2_id]
)?;
```

### 1.2 Storage Items

| Item                | Type                             | Description                                   |
| ------------------- | -------------------------------- | --------------------------------------------- |
| `Schemas`           | `map SchemaId => Vec<u8>`        | Stored DSL spec for each schema version.      |
| `AssetStates`       | `map AssetId => AssetStruct`     | On-chain state for each asset instance.       |
| `TransitionHistory` | `map TransitionId => Vec<Event>` | Recorded events for each executed transition. |

### 1.3 Events

| Event                                               | Parameters              | Description                                      |
| --------------------------------------------------- | ----------------------- | ------------------------------------------------ |
| `SchemaRegistered(SchemaId, who: AccountId)`        | `SchemaId`, `AccountId` | Fired when a new schema is registered.           |
| `TransitionExecuted(TransitionId, inputs, outputs)` | IDs and lists of assets | Emitted after a transition finishes.             |
| Custom domain events (from `emits` DSL)             | Varies by transition    | Domain-specific notifications (e.g., `Crafted`). |

---

## 2. Unity / C# SDK

Provided as the `Ajuna.SAGE.Unity` package, it offers strongly-typed bindings and behaviours:

### 2.1 Generated Classes

```csharp
public class Player : SageAsset {
    public byte Health { get; set; }
    public BigInteger Xp { get; set; }
}

public class Consumable : SageAsset {
    public byte HealingPower { get; set; }
    public bool SingleUse { get; set; }
}
```

### 2.2 Core Components

| Type            | Description                                              |
| --------------- | -------------------------------------------------------- |
| `SageClient`    | Connects to a Substrate node, submits extrinsics.        |
| `SageBehaviour` | MonoBehaviour that dispatches transitions on user input. |
| `SageConfig`    | ScriptableObject for RPC endpoint & keypair settings.    |

**Example:**

```csharp
var client = new SageClient(config.Endpoint, config.KeyPair);
var result = await client.ExecuteTransitionAsync("eat", new ulong[]{ penguinId, fishId });
```

---

## 3. TypeScript / Web SDK

Available as the `@ajuna/sage-sdk` NPM package:

### 3.1 Initialization

```ts
import { SageApi } from '@ajuna/sage-sdk';

const api = new SageApi({
  endpoint: 'ws://127.0.0.1:9944',
  keypair: keyring.addFromUri('//Alice')
});
```

### 3.2 Methods

| Method                                              | Description                                   |
| --------------------------------------------------- | --------------------------------------------- |
| `registerSchema(schema: object)`                    | Upload or upgrade an asset schema.            |
| `executeTransition(name: string, inputs: number[])` | Run a transition on-chain.                    |
| `queryAsset(assetId: number)`                       | Fetch asset state by ID.                      |
| `subscribeEvents(callback)`                         | Listen to SAGE events (transitions & custom). |

**Example:**

```ts
await api.registerSchema(mySchemaJson);
const tx = await api.executeTransition('eat', [penguinId, fishId]);
await tx.wait();
```

---

## 4. CLI & Codegen (`sage-cli`)

Command-line interface for project scaffolding, codegen, and schema validation.

| Command                       | Description                                                |
| ----------------------------- | ---------------------------------------------------------- |
| `sage init <project>`         | Scaffold a new SAGE game project (Rust + client bindings). |
| `sage codegen --lang csharp`  | Generate C# classes from on-chain schema.                  |
| `sage codegen --lang ts`      | Generate TypeScript types & clients.                       |
| `sage validate <schema.json>` | Validate your asset DSL JSON against the pallet.           |

```bash
# Scaffold, bind, and validate
sage init MyGame
cd MyGame
sage codegen --lang ts
sage codegen --lang csharp
sage validate schema.json
```

---

## 5. Researcher APIs

- **Python Client**: Available via `pip install ajuna-sage-py`.
- **Data Extraction Scripts**: In `scripts/` folder, including `extract_events.py` and `simulate_transitions.py`.

```python
from ajuna_sage_py import SageClient
client = SageClient(endpoint='ws://127.0.0.1:9944')
assets = client.query_asset(1234)
```

---

## References

- [pallet-sage API](https://github.com/ajuna-network/pallet-sage/blob/main/src/lib.rs)
- [Unity SDK Repo](https://github.com/ajuna-network/sage-unity)
- [TypeScript SDK](https://github.com/ajuna-network/sage-js)
- [sage-cli](https://github.com/ajuna-network/sage-cli)

