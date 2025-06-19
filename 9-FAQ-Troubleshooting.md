# FAQ & Troubleshooting

This section answers common questions about SAGE, including funding, development, and usage.

---

## Troubleshooting

### **Q: I see “Schema not found” when executing a transition.**  
**A:** Ensure you have called `registerSchema` (or submitted `create_schema`) with your current asset DSL spec. The on-chain schema must match the client codegen version.

### **Q: Transitions revert with `PreConditionFailed` errors.**  
**A:** Check your pre-conditions:
- Confirm the caller owns all input assets.  
- Verify asset types match the transition inputs.  
- Use the `compare` predicate properly (e.g., `compare(Input0.health, ">=", 10)`).

### **Q: Unit tests in Unity fail with missing DLL references.**  
**A:** Make sure all generated DLLs (`Ajuna.SAGE.Core.dll`, `Ajuna.Core.Generic.dll`, `SageUnityLib.dll`) reside in `Assets/Plugins/`. Rebuild your .NET class library with `CopyLocalLockFileAssemblies` enabled.

### **Q: TypeScript client can’t parse an event.**  
**A:** Run `sage codegen --lang ts` after any DSL change. Ensure your `@ajuna/sage-sdk` version matches the on-chain spec.

---
## Funding & Grant Questions

### **Q: Why was funding needed for SAGE?**
**A:** SAGE is a framework that empowers developers to build and prototype blockchain-integrated games rapidly—often in just a few days. It abstracts much of the complexity of Substrate and Rust, providing a practical starting point for on-chain game mechanics. As an open-source initiative, SAGE removes technical entry barriers and enhances the developer experience within the Polkadot gaming ecosystem.

### **Q: Why should the Polkadot Treasury fund SAGE?**
**A:** Treasury funding accelerates key capabilities that benefit the Polkadot ecosystem:
- **Developer Onboarding:** Accessible tooling (Unity, Web) simplifies entry into Substrate-based game development.  
- **On-Chain Game Logic:** Full asset lifecycle management—transitions, progression, ownership—runs directly on-chain.  
- **Modular System:** Reusable modules (trading, tournaments, free-to-play mechanics) let teams stand up games without reinventing core systems.  
- **Hackathon & Workshop Support:** Ready-to-use playground games and demos facilitate learning, hackathons, and workshops.  
- **Project Maturity:** Since mid-2024, SAGE has been functional, tested, and actively evolving with community feedback.

### **Q: Why doesn’t Ajuna finish SAGE without Treasury support?**
**A:** While Ajuna Network front-loaded most development, on-chain funding provides crucial community recognition and decentralized endorsement:
- **Recognition & Adoption:** Treasury approval signals Polkadot community buy-in, driving broader adoption.  
- **Eligibility & Merit:** A Web3 Foundation follow-up grant application was not awarded due to eligibility criteria—on-chain funding bridges that gap.  
- **Sustainability:** Most developers engage when institutional support validates tooling; Treasury backing ensures ongoing maintenance, audits, and documentation.

### **Q: What does the Polkadot gaming ecosystem gain?**
**A:** Funding SAGE delivers:
- A local development playground (Substrate chain, backend, frontend) for hands-on learning.  
- Two open-source demo games (Full House Fury, Casino Jam) that teams can fork and extend.  
- A Unity prototyping engine enabling rapid iteration on gameplay without blockchain prerequisites.  
- Integration with Polkadot SDKs for Unity (mobile) and web (via Polkadot.js and PAPI).  

### **Q: How was SAGE actually funded?**
**A:** Ajuna Network front-loaded the vast majority of SAGE’s development budget, covering core engine design, SDK creation, tooling and initial security audits. After this initial investment, only a small on-chain allocation succeeded: Polkadot Treasury Referendum #1543 (~ 80 000 USDT) was approved in May 2025 to fund final documentation, additional security reviews, and developer-UX improvements. The earlier Referendum #1509 did not pass, and no Web3 Foundation grant was awarded due to eligibility criteria.

---



_For more detailed troubleshooting, consult the Discord community or submit an issue on the GitHub repo._

