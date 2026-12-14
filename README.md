# AI Governance Capstone | Digital Customer Onboarding

*Bhargavi Yallapragada · December 2026 · Simulation using synthetic data*

**The challenge.** An onboarding prototype classified a utility bill as an identity document because it contained both identity and address clues. I used that case to test whether the workflow could flag uncertainty and keep a human reviewer in control of the decision.

**My work.** I tested eight user acceptance scenarios covering document intake, privacy, reviewer access, and human approval. I helped route conflicting document signals to manual review and verified that the audit trail could trace denied access and privacy refusals.

**Results.** I tracked six findings through remediation, retesting, and simulated governance sign-off. All **16 automated checks passed** in GitHub Actions. Classifier accuracy improved from **10/12 to 11/12** on the same synthetic samples. The raw model still missed the mixed-document example, which the application routed to a reviewer.

**My recommendation.** Continue sandbox testing and hold live onboarding pending independent model validation, real document verification, and stronger audit protections.
