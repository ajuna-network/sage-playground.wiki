# Transition & Rule Language

The Transition & Rule Language in SAGE defines how assets move and interact on-chain. It pairs with the Asset Specification DSL to form a complete game logic framework.

---

## 1. Defining Transitions (Rust Macro)

Use the `transition!` macro in your runtime (inside `pallet-sage`) to declare transitions:

```rust
// In your runtime's lib.rs
use pallet_sage::transition;

transition! {
    /// The "eat" transition: Player consumes a Consumable to gain health
    name: "eat",
    inputs: [Player, Consumable],
    outputs: [Player],
    /// Pre-conditions: caller owns both assets and types match
    pre_conditions: [
        caller_owns(Input0),
        caller_owns(Input1),
        type_is(Input0, "Player"),
        type_is(Input1, "Consumable")
    ],
    /// Post-logic: adjust Player health and delete Consumable
    post_logic: "Input0.health = min(Input0.health + Input1.healing_power, 100);",
    /// Events: emitted after execution
    emits: ["Eaten(Input0.id, Input1.id)"]
}
```

### 1.1 Transition Fields

- **name**: Unique identifier for the transition.
- **inputs**: Ordered list of asset types consumed.
- **outputs**: List of asset types produced.
- **pre\_conditions**: List of predicates to check before execution.
- **post\_logic**: Inline Rust-like expression string to mutate asset fields.
- **emits**: Optional custom event names with parameters.

## 2. Pre-Conditions & Predicates

Built-in predicates allow concise, declarative guards:

| Predicate                     | Description                                  |
| ----------------------------- | -------------------------------------------- |
| `caller_owns(InputN)`         | Transaction sender must own asset at index N |
| `type_is(InputN, "T")`        | Asset at index N must be of type `T`         |
| `has_field(InputN, "f")`      | Asset must have non-null field `f`           |
| `compare(InputN.f, >, value)` | Numeric comparison on a field                |

You can combine them with logical operators in Rust code if needed by writing custom validators (via `#[validate]`).

## 3. Post-Conditions & Logic

- **Inline Logic**: Use simple expressions in `post_logic`. Assign to fields using `InputN.field = expr;`.
- **Custom Functions**: For complex logic, reference a runtime helper:

```rust
post_logic: "custom_heal(Input0, Input1)"
```

## 4. Event Emission

By default, SAGE emits generic events:

```rust
Event::TransitionExecuted { name, inputs, outputs }
```

Use `emits` to declare domain-specific events in your pallet:

```rust
emits: ["Crafted(ItemA.id, ItemB.id)"]
```

This generates:

```rust
emit_event(Event::Crafted(input0_id, input1_id));
```

## 5. JSON Representation for Clients

The `sage-cli` also emits a JSON spec for transitions, enabling codegen:

```json
{
  "transitions": [
    {
      "name": "eat",
      "inputs": ["Player","Consumable"],
      "outputs": ["Player"],
      "pre_conditions": ["caller_owns(0)","type_is(1, 'Consumable')"],
      "post_logic": "Input0.health = min(...)",
      "emits": ["Eaten"]
    }
  ]
}
```

Clients in TS/C#/Python generate:

- Strongly-typed methods to call transitions
- Validation of pre-conditions off-chain
- Parsing of emitted events into domain objects

---

## 6. Example: Crafting Transition

```rust
transition! {
    name: "craft",
    inputs: [Material, Material],
    outputs: [Weapon],
    pre_conditions: [type_is(Input0, "Material"), type_is(Input1, "Material")],
    post_logic: "let combined = Input0.quality + Input1.quality; let quality = combined / 2; output0.quality = quality;",
    emits: ["Crafted(Output0.id, Input0.id, Input1.id)"]
}
```

This defines a two-input crafting transition that averages material quality to produce a weapon.

---

## 7. References

- [Rust Macro Definition (](https://github.com/ajuna-network/pallet-sage/blob/main/src/lib.rs#LXX)[`transition!`](https://github.com/ajuna-network/pallet-sage/blob/main/src/lib.rs#LXX)[)](https://github.com/ajuna-network/pallet-sage/blob/main/src/lib.rs#LXX)
- [JSON Spec Emitter (](https://github.com/ajuna-network/sage-cli/blob/main/src/codegen/transition_json.rs)[`sage-cli`](https://github.com/ajuna-network/sage-cli/blob/main/src/codegen/transition_json.rs)[)](https://github.com/ajuna-network/sage-cli/blob/main/src/codegen/transition_json.rs)

