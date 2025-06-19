# Game Developer Journey

This path will get you up and running with SAGE in a Unity/C# environment. Follow each step in order:

---

## 0. Unity Project Setup with SAGE Integration

**Goal:** Create a new Unity project and import the SAGE core DLLs.  
> **Read more:** [`0_project_setup.md`](https://github.com/ajuna-network/sage-playground/blob/tutorial/tutorial/game_dev/docs/0_project_setup.md)

---

## 1. Basic HelloSage Integration

**Goal:** Verify that the SAGE assembly is loaded in Unity and log its version.  
> **Read more:** [`1_hello_sage.md`](https://github.com/ajuna-network/sage-playground/blob/tutorial/tutorial/game_dev/docs/1_hello_sage.md)

---

## 2. Define Assets in C#

**Goal:** Author your first asset schema classes (`Player`, `Consumable`, `Currency`) using the SAGE attributes.  
> **Read more:** [`2_define_assets.md`](https://github.com/ajuna-network/sage-playground/blob/tutorial/tutorial/game_dev/docs/2_define_assets.md)

---

## 3. Define Transitions in C#

**Goal:** Create transition methods (e.g. `Eat`, `Mint`, `Burn`) decorated with `SageTransition`.  
> **Read more:** [`3_define_transitions.md`](https://github.com/ajuna-network/sage-playground/blob/tutorial/tutorial/game_dev/docs/3_define_transitions.md)

---

## 4. Build the “Penguin Eats Fish” Demo

**Goal:** Bring your schema and transitions into a working scene with UI controls.  
> **Read more:** [`4_penguin_demo.md`](https://github.com/ajuna-network/sage-playground/blob/tutorial/tutorial/game_dev/docs/4_penguin_demo.md)

---

## 5. Connect to a Local Node & Dispatch Extrinsics

**Goal:** Wire your Unity client up to a Substrate node and send SAGE calls on-chain.  
> **Read more:** [`5_connect_and_dispatch.md`](https://github.com/ajuna-network/sage-playground/blob/tutorial/tutorial/game_dev/docs/5_connect_and_dispatch.md)

---

## 6. Inspect On-Chain State & Events

**Goal:** Use the Unity Console and Polkadot.js apps to follow asset updates and events.  
> **Read more:** [`6_inspect_state.md`](https://github.com/ajuna-network/sage-playground/blob/tutorial/tutorial/game_dev/docs/6_inspect_state.md)

---

## 7. Debugging & Automated Testing

**Goal:** Write headless Unity tests to validate your transitions and asset balances.  
> **Read more:** [`7_debugging_testing.md`](https://github.com/ajuna-network/sage-playground/blob/tutorial/tutorial/game_dev/docs/7_debugging_testing.md)

---

## Next Steps

Once you’ve worked through all 8 steps, you’ll have a fully working on-chain game prototype in Unity. From here you can:

- Extend your asset schemas with new properties  
- Compose multi-step transitions (crafting, merging, splitting)  
- Hook into governance (DAO-driven rule upgrades)  
- Build analytics dashboards on emitted events  

👉 Ready for more? Jump over to the **Blockchain Dev Journey** or **Research & Analytics** pages in the wiki sidebar.  
