# TestigentAI

**AI-powered test automation and quality engineering platform**

![Version](https://img.shields.io/badge/Version-v1.11.0-2563EB) ![Status](https://img.shields.io/badge/Status-Stable%20internal%20baseline-2D6A4F) ![Source](https://img.shields.io/badge/Product%20source-Private-475569)

Developed by **Raushan Raj**. This public repository is a product showcase, not a distribution of the underlying implementation.

## The problem

Creating and maintaining automation across evolving applications requires substantial engineering effort: understanding requirements, exploring application behavior, reusing framework components, managing test data and investigating failures. TestigentAI is designed to streamline this lifecycle while preserving human oversight and reliable execution.

## Product capabilities

| Capability | Description |
| --- | --- |
| Requirement-driven authoring | Turn reviewed Markdown requirements into test scenarios and automation proposals. |
| Framework onboarding | Work with existing Playwright projects and support new project creation. |
| Reusable automation | Reuse compatible fixtures, Page Objects and workflows. |
| Data-driven testing | Generate editable datasets in Excel, CSV, JSON, XML, YAML and TypeScript. |
| AI integration | Provider-independent generation and retrieval of relevant knowledge. |
| Quality controls | Validate generated source and assertions before applying changes. |
| Runtime data | Secure environment references and readiness checks. |
| Execution and reporting | Run automation, collect results and inspect assertion and failure diagnostics. |

## Typical workflow

```mermaid
flowchart LR
    A[Requirements] --> B[Review scenarios and application evidence]
    B --> C[Generate automation preview]
    C --> D[Review and apply]
    D --> E[Configure runtime test data]
    E --> F[Execute Playwright tests]
    F --> G[Review results and diagnostics]
```

## Technology overview

The platform combines Python-based intelligence services, TypeScript and Playwright automation, LLM integration, RAG and PostgreSQL/pgvector. It follows a modular design with review and validation boundaries between generation and execution.

## Validation and current status

**v1.11.0 — stable internal baseline (December 2026).**

| Validation | Observed result |
| --- | --- |
| Source guard and encoder suite | 176 passed |
| Product regression suite | 234 passed, 1 skipped |
| Total across these two suites | 410 passing checks |
| Separate live SauceDemo regression | 5 passed, 0 failed |

The five-test demo exercised connectivity, successful authentication, two negative authentication cases and a complete shopping-cart workflow. Runtime credentials were configured for that run. The data-driven generation workflow has been demonstrated live; initial-request reliability and broader application, provider, operating-system and CI/CD acceptance require further validation. This internal baseline is not a certified commercial release.

## Product demonstration

A screen-sharing demonstration is available on request. Future public demo recordings and sanitized screenshots will be added here after review.

## Availability and intellectual property

This repository contains public-facing descriptive material only. The TestigentAI product implementation is maintained privately. It does not provide an installation package, access to private repositories, production service or license to the proprietary implementation.

For interviews, technical discussions, or evaluation inquiries, visit [Raushan Raj’s GitHub profile](https://github.com/raushan-raj-ai-engineer).
