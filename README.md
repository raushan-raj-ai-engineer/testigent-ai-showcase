<div align="center">

# TestigentAI

### Trustworthy AI-powered test automation and quality engineering

**From business requirements to reusable automation and evidence-driven quality decisions.**

![Version](https://img.shields.io/badge/Version-v1.11.0-2563EB?style=flat-square)
![Status](https://img.shields.io/badge/Status-Stable%20internal%20baseline-2D6A4F?style=flat-square)
![Source](https://img.shields.io/badge/Product%20source-Private-475569?style=flat-square)

[Watch the demo](#product-walkthrough) · [Capabilities](#product-capabilities) · [Workflow](#from-requirements-to-results) · [Engineering principles](#what-makes-testigentai-different) · [Validation](#validation-and-release-status) · [Request a demonstration](#product-demonstration)

</div>

---

## Product walkthrough

**Watch the 99-second TestigentAI walkthrough** — actual product footage with chapter captions, edited for public viewing.

https://github.com/user-attachments/assets/30f39e1b-1367-46c1-89cb-a1f01a1d14e2

| Time | What's demonstrated |
| --- | --- |
| 0:05 | Unified quality dashboard |
| 0:17 | Requirement-driven authoring |
| 0:27 | Reviewed test execution |
| 0:40 | Execution outcomes |
| 0:53 | Step-level evidence |
| 1:05 | Assertion diagnostics |
| 1:14 | Intelligent failure analysis |

The demonstration deliberately includes an assertion failure and its investigation. A trustworthy automation platform should help engineers understand failures without silently changing expected business behaviour.

*Full HD MP4 · Silent, captioned demonstration · Recorded December 18, 2026, before the v1.11.0 checkpoint. This footage demonstrates earlier product capabilities, not complete acceptance of the latest baseline.*

If playback is unavailable in your browser, use the [MP4 file](https://github.com/raushan-raj-ai-engineer/testigent-ai-showcase/blob/main/TestigentAI_Product_Walkthrough.mp4) to download and watch locally.

---

## Why TestigentAI?

**The next evolution of test automation is not more AI calls. It is better engineering decisions with less repeated AI intervention.**

Traditional automation demands continuous effort to translate requirements into tests, maintain frameworks as applications evolve, manage test data and investigate failures. Generative AI can accelerate these activities, but introducing AI without engineering safeguards creates new challenges: repeated inference costs, inconsistent outputs, unnecessary framework duplication and the risk of hiding real application defects.

TestigentAI is designed to address both sides of this problem: accelerate quality engineering while preserving the reliability, maintainability and business intent of conventional automation.

| Engineering challenge | TestigentAI's approach |
| --- | --- |
| Repeated manual test authoring | Requirement-driven, context-aware generation grounded in reviewed application and framework knowledge. |
| Maintaining existing automation investments | Onboard Playwright frameworks, reuse compatible components and generate reviewable, maintainable tests. |
| Repeated AI requests for known problems | Prefer deterministic automation and compatible approved recovery knowledge; use AI as a bounded fallback when enabled and needed. |
| Automation knowledge lost between executions | Capture validated recovery knowledge for human review and approved reuse, building a governed learning foundation over time. |
| Self-healing that could hide defects | Validate eligible recovery actions without silently weakening business assertions; report unresolved failures with evidence. |
| Operational cost and latency | Reduce avoidable inference through approved knowledge and validated source reuse; actual savings depend on workload and cache effectiveness. |
| AI vendor dependency | Provider-independent integration with configurable AI usage rather than a mandatory model call for every action. |
| Difficult release decisions | Deterministic Playwright execution, explicit assertions and evidence-driven reporting for engineering review. |

### Learn once, validate, approve and reuse

Rather than treating every recurring automation problem as a new AI task, TestigentAI is designed to benefit from previously validated and approved knowledge. A compatible cached recovery can avoid another LLM request while preserving the original test intent. This behavior has been demonstrated in a controlled browser qualification with a simulated AI provider; broader native healing acceptance remains ongoing.

This is application-level learning, not model-weight fine-tuning. It establishes a foundation for future model adaptation without making retraining a prerequisite for effective automation.

The platform is application-independent and builds on familiar Playwright practices, combining AI-assisted authoring, governed learning, secure test data, reusable frameworks and deterministic execution in a review-first workflow.

**Generate intelligently. Execute deterministically. Learn responsibly. Reuse confidently.**

[Explore the cache-first recovery and approved learning lifecycle](#cache-first-recovery-flow).

## Product capabilities

| Capability | Engineering value |
| --- | --- |
| **Requirement-driven authoring** | Convert reviewed requirements into test scenarios and automation proposals; keep the intended business outcome visible. |
| **Existing framework onboarding** | Work with existing Playwright projects or create a new project; reuse compatible fixtures, Page Objects and workflows. |
| **Context-aware AI generation** | Use relevant requirements, reviewed application evidence and framework knowledge to ground generation. |
| **Data-driven automation** | Generate separate editable datasets in Excel, CSV, JSON, XML, YAML and TypeScript alongside reusable test source. |
| **Review-first automation** | Inspect generated files and validate source, test structure and assertions before applying changes. |
| **Secure runtime test data** | Use environment references and runtime readiness checks rather than embedding credentials in generated source. |
| **Intelligent source reuse** | Reuse compatible validated source during supported format changes to reduce unnecessary model calls. |
| **Approved learning and knowledge reuse** | Reuse reviewed, compatible automation recovery knowledge across executions, reducing repeated LLM requests while preserving test intent. |
| **Execution and diagnostics** | Run Playwright automation and inspect test outcomes, assertion mismatches and available execution evidence through reporting. |
| **Provider-independent AI** | Separate the AI integration from the automation framework so generation is not architecturally tied to one LLM provider. |

## From requirements to results

```mermaid
flowchart TD
    A["Business requirements"] --> B["Review scenarios and application evidence"]
    B --> C["AI-assisted automation authoring"]
    C --> D{"Review and validate"}
    D -->|Revise| C
    D -->|Approve| E["Reusable test source and editable datasets"]
    E --> F["Runtime test data readiness"]
    F --> G["Playwright execution"]
    G --> H["Results, assertions and failure diagnostics"]
    H --> I["Engineering review and improvement"]
```

The user remains in control of what gets generated, reviewed, applied and executed. AI assists the lifecycle; Playwright performs the actual browser execution and assertions.

## What makes TestigentAI different

### 1. AI is a capability, not a dependency for every action

Use AI when contextual understanding or generation adds value. Prefer existing framework components, validated knowledge and deterministic rules when they can solve the problem reliably.

The goal is to reduce unnecessary AI calls and automation duplication without compromising coverage or maintainability.

### AI efficiency: approved learning and knowledge reuse

TestigentAI is designed to become more efficient as its reviewed automation knowledge grows. Previously validated and approved knowledge can be reused for compatible scenarios instead of repeatedly asking a language model to solve the same problem.

This approach is intended to reduce unnecessary inference requests, token consumption and latency while maintaining reviewability and the original business expectations. It also complements validated source reuse during supported data-format changes.

### Cache-first recovery flow

```mermaid
flowchart TD
    A["Execute existing automation"] --> B{"Action succeeds?"}
    B -->|Yes| Z["Continue test with original assertions"]
    B -->|No| C{"Healing enabled and failure eligible?"}
    C -->|No| X["Report failure with evidence"]
    C -->|Yes| D{"Compatible approved recovery available?"}
    D -->|Yes| E["Reuse approved cache - no LLM request"]
    E --> F{"Recovery validated?"}
    F -->|Yes| Z
    F -->|No| G{"AI fallback enabled and configured?"}
    D -->|No| G
    G -->|No| X
    G -->|Yes| H["AI-assisted recovery proposal"]
    H --> I{"Recovery validated?"}
    I -->|No| X
    I -->|Yes| Z
    I -->|Successful recovery| J["Stage learning for review"]
    J --> K{"Human approval?"}
    K -->|Approved| L["Store reusable approved knowledge"]
    K -->|Rejected| M["Do not reuse"]
    L -.->|Future compatible execution| D
    classDef cache fill:#d1fae5,stroke:#0f766e,color:#134e4a
    classDef ai fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef guard fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef fail fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class E,L cache
    class H ai
    class C,D,F,G,I,K,J guard
    class X,M fail
```

*Conceptual recovery and learning lifecycle, not proprietary implementation detail. Original business assertions remain authoritative. AI is a bounded fallback, not a mandatory dependency. Broader native healing acceptance remains ongoing.*

In a separate controlled browser qualification using a simulated AI provider, approved recovery knowledge was reused successfully without additional model requests after approval. This demonstrates the potential of governed knowledge reuse; it is not a production-wide cost or performance benchmark.

**Approved learning is not model fine-tuning.** The reviewed learning foundation can support future model adaptation, but cache reuse does not change model weights. No fine-tuned model or trained-model performance claim is made for the current baseline.

### 2. A passing test is not the same as a valid test

Consider a login test that fails because the application remains on the login page instead of navigating to the expected destination.

An intelligent platform should help engineers distinguish between incorrect runtime data, an automation defect and an application regression. It should not simply change the URL assertion to match the observed result.

**The expected business behaviour must remain the source of truth.**

### 3. Self-healing must be governed

Recovering from a changed locator can be useful. Silently weakening a business assertion is not.

Controlled self-healing, auditable decisions and preservation of test intent are core design principles. The broader native healing integration remains an area of ongoing acceptance and improvement.

### 4. Enterprise automation must be maintainable

Generated automation should follow the existing project's conventions, reuse compatible components and remain reviewable by engineers. Security, test data separation, repeatable execution and meaningful reporting are part of the design, not afterthoughts.

## Practical example: validating an end-to-end shopping cart workflow

The following is a sanitized demonstration of how the platform can be used. It does not expose proprietary product code.

| Step | Expected behaviour |
| --- | --- |
| Authenticate using approved runtime data | The inventory page is displayed. |
| Add an item to the cart | The cart count reflects the added item. |
| Open the cart | The selected item is visible. |
| Remove the item | The item is no longer present. |

A generated automation proposal can reuse an existing login workflow and keep credentials as environment references. Editable test data and explicit business assertions remain separate concerns.

This example demonstrates a general requirement-to-test workflow; the platform is not hardcoded to the demonstration application.

## Designed for quality engineering teams

| Audience | Potential use |
| --- | --- |
| Test automation engineers and SDETs | Accelerate test authoring, reuse frameworks and maintain data-driven suites. |
| Test automation architects | Establish consistent generation, validation and framework engineering practices. |
| QA leads and engineering managers | Improve the visibility of test intent, execution outcomes and failure evidence. |
| AI quality engineers | Explore the relationship between LLM-assisted decisions, validation and deterministic execution. |

## Technology overview

| Layer | Technology and approach |
| --- | --- |
| Automation | TypeScript, Playwright, reusable Page Objects and workflows |
| Intelligence | Python, LLM integration, retrieval-augmented generation (RAG) |
| Knowledge and reporting | PostgreSQL, pgvector and execution diagnostics |
| Quality controls | Structured generation, source validation, explicit assertions and review |
| Runtime | Secure test data references, configurable execution and reporting |

This is a high-level public overview. Proprietary implementation details, internal prompts, source code and private configuration are intentionally excluded.

## Validation and release status

**Current internal baseline: v1.11.0 — December 2026**

| Validation evidence | Observed result |
| --- | ---: |
| Source guard and encoder regression | 176 passed |
| Product regression | 234 passed, 1 skipped |
| Combined passing checks across both suites | **410** |
| Separate live SauceDemo regression | **5 passed, 0 failed** |

The live demonstration covered connectivity, positive and negative authentication, and a complete shopping cart workflow. Correct runtime credentials were configured for that execution.

Single-row JSON generation and execution have been demonstrated. The six editable data formats are covered by automated validation; full live acceptance across formats, providers, operating systems and applications is not yet established. First-attempt generation reliability and complete runtime UI, CI/CD and native healing acceptance remain areas for further work.

**v1.11.0 is a stable internal development baseline, not a certified commercial release.** The figures above are recorded validation results, not performance or coverage guarantees for customer applications.

## Product demonstration

A live screen-sharing demonstration can cover:

1. Onboard an existing Playwright framework.
2. Review requirements and generate test scenarios.
3. Preview reusable automation and editable test data.
4. Review and apply approved source.
5. Execute tests and inspect the reporting experience.

For a quick overview, [watch the recorded product walkthrough](#product-walkthrough) above. A more detailed live demonstration is available on request.

For technical discussions, interviews or product evaluation inquiries, connect with [Raushan Raj on LinkedIn](https://www.linkedin.com/in/raushan-raj-ai-engineer/) or explore the [engineering portfolio](https://github.com/raushan-raj-ai-engineer).

## Availability and intellectual property

TestigentAI is a privately maintained product developed by **Raushan Raj**. This repository is a public-facing product showcase only, not an installation package, hosted service or open-source distribution of the product.

No proprietary source code, private repository access, credentials or customer information is provided here. No license to the proprietary implementation is granted by this showcase.

---

<div align="center">

**AI should improve our confidence in automation, not merely increase the number of passing tests.**

[Professional portfolio](https://github.com/raushan-raj-ai-engineer) · [Connect on LinkedIn](https://www.linkedin.com/in/raushan-raj-ai-engineer/)

</div>
