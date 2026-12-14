# Quality architecture in the pipeline

[🇧🇷 Português](README.md) · 🇺🇸 English

> **Synthetic example.** This diagram is generic and was created for demonstration; it does not represent any company's topology, systems, or configuration.

The diagram shows where each kind of check fits in the delivery cycle and what blocks progress. It underpins the strategy described in the [case study](../case-studies/risk-based-quality-strategy.en.md).

```mermaid
flowchart LR
    subgraph PR["Pull request"]
        A[Static analysis<br/>and unit tests] --> B[API and<br/>contract tests]
    end
    subgraph CI["Integration pipeline"]
        C[E2E smoke<br/>critical journeys] --> D[Performance<br/>tests]
    end
    subgraph PROD["Production"]
        E[Gradual rollout] --> F[Observability<br/>and alerts]
    end
    B -->|quality gate| C
    D -->|quality gate| E
    F -.->|feeds the<br/>risk map| A
```

## Principles

| Layer | Question it answers | Blocks merge or deploy? |
| --- | --- | --- |
| Static analysis and unit tests | Does the code do what the developer intended? | Yes |
| API and contract | Do business rules and integrations still hold? | Yes |
| E2E smoke | Do the critical journeys work end to end? | Yes |
| Performance | Does the system handle the expected load within the agreed limit? | Yes, for critical flows |
| Observability | Are real users getting the expected experience? | No, but it triggers alerts and rollback |

- Each risk is tested at the cheapest layer that can catch it.
- Flaky tests go to quarantine with an owner and a deadline, so they do not weaken the quality gates.
- What happens in production feeds the risk map and changes the strategy.
